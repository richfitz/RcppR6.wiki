<div id="header">

#### *Rich FitzJohn* {.author}

#### *2015-06-03* {.date}

</div>

RcppR6 is a code generation approach for exposing C++ classes as R
classes. It makes it possible to define a class in C++ and expose it in
R as an [R6](https://github.com/wch/R6) class, with reference semantics
for the class on the R side.

This first example walks through setting up the example used in the
package [README](https://github.com/richfitz/RcppR6). This example
creates a simple “circle” class to show a few features of the package.

``` {.sourceCode .cpp}
#include <RcppCommon.h>

class circle {
public:
  double radius;
  circle(double r) : radius(r) {}
  double area() const {
    return M_PI * radius * radius;
  }
  double circumference() const {
    return M_PI * 2 * radius;
  }
  void set_circumference(double c) {
    if (c < 0) {
      Rcpp::stop("Circumference must be positive");
    }
    radius = c / (2 * M_PI);
  }
};
```

What we want is some way if exposing this class to R so that we could
interact with the methods directly. The usual approach with annotating
with

    // [[Rcpp::export]]

won’t work here because that only wraps free functions; we need a way to
generate these free functions and to organise getting an object that
will keep the state of the class (here, the `radius` field).

RcppR6 currently requires working in a package structure: this is
encouraged in the [Rcpp intro](TODO:LINK) anyway. Eventually it might
support inline use, but that is not currently supported.

RcppR6 also requires a particular structure to a package (this might
change!) because it needs to be able to `#include` all the class
definitions in ways that plain Rcpp attributes don’t need.

``` {.plain}
README
|-+= inst
| |-+= include
| | \--= README.h
| \--= RcppR6_classes.yml
|--= DESCRIPTION
\--= NAMESPACE
```

(note that the *package* here is called README, as this is the package
used in generating the README for RcppR6 - OK that’s probably
confusing).

A file `<package_name>.h` is required within `inst/include`; this file
must include *all* class definitions that RcppR6 is to wrap. So for this
package `README`, the above definition is included there.

The main work is in the file `inst/RcppR6_classes.yml` this is a
[yaml](http:/yaml.org) file containing key/value pairs indicating how to
export the class.

``` {.sourceCode .yaml}
circle:
  constructor:
    args: [radius: double]
  methods:
    area:
      return_type: double
  active:
    circumference:
      name_cpp: circumference
      name_cpp_set: set_circumference
      access: member
      type: double
    radius: {access: field, type: double}
```

This is the main file that needs editing to organise export of the
class. Compared with Rcpp modules it contains a lot of type information
that could have been lifted from the class definition, but future
versions may remove this limitation.

The yaml is hopefully fairly self-explanatory, and illustrates *almost*
all of the features needed features. Below, I’ll walk through each
section in turn: the constructor, the method, and then the “active”
fields.

First, a **constructor**; this is the function that creates the object.

``` {.sourceCode .yaml}
  constructor:
    args: [radius: double]
```

The `args` element is a yaml ordered map (by definition a map in yaml is
not ordered, but ordering is critical here). Each pair in the args is of
the form: `<name>: <type>`, so this just says that there is one
argument, `radius`, which has type `double`. Note that the name need not
match up with the name in the C++ class (and does not here) but the name
must be valid in *both* R and C++. That means no dots are allowed.

If the type contains colons (e.g., `std::string`) it will probably be
required to enclose the type in double quotes or the yaml parser will
throw an error.

An alternative way of writing the arguments using an ordered map in yaml
is:

``` {.sourceCode .yaml}
    args:
      - {radius: double}
```

with additional arguments as additional list elements (`-`).

By default (and above) this will use the constructor of the C++ class,
but it is possible to specify a free function that returns an object of
class `circle`. So if you had:

``` {.sourceCode .cpp}
circle make_circle(double radius) {
  return circle(radius);
}
```

you could use that by writing:

``` {.sourceCode .yaml}
  constructor:
    name_cpp: make_circle
    args: ... # as above
```

In the generated object, a function with the name of the class will be
generated (so `circle`) taking the one argument `radius`. (Note that
this differs from the usual way that R6 objects are generated).

``` {.sourceCode .r}
circle(1.0) # would create a circle with radius 1.0
```

Next, one **method** is defined in the yaml:

``` {.sourceCode .yaml}
  methods:
    area:
      return_type: double
```

The `methods` field contains any number of methods; here, only the
method `area` is defined.

Each method may contain an `args` element (as the constructor did) but
here it is omitted because the function has no arguments.

The field `return_type` is required; here the method is going to return
a `double`.

If `x` is a circle object, created by the constructor `circle` above,
then the method would be used by writing:

``` {.sourceCode .r}
r$area()
```

Instead of using class methods, RcppR6 can also use functions that take
references to objects and turn these into methods in the generated
object. So if we had a function:

``` {.sourceCode .cpp}
double circle_area(const circle& x) {
  return x.area();
}
```

that could be specified above by writing:

``` {.sourceCode .yaml}
  area:
    return_type: double
    access: function
    name_cpp: circle_area
```

The field `access` takes values “member” (the default, indicating a
member function) or `function`, indicating a free function. The field
`name_cpp` is the name of the function (or member) in C++. The actual
name `area` will be used in the generated object.

Finally, two **active fields** are specified; `circumference` and
`radius`:

``` {.sourceCode .yaml}
  active:
    circumference:
      name_cpp: circumference
      name_cpp_set: set_circumference
      access: member
      type: double
    radius: {access: field, type: double}
```

The first, `circumference` provides both setters and getters (`name_cpp`
and `name_cpp_set`, respectively). The getter could be ommited here
because it shares the same name as the R name for the field.

Getters must be a function that takes no arguments and return a thing
that they get, while setters must take a single thing and return void.
It’s probably a good idea for a getter to be a const method (see the C++
definition of `circumference` above), but that’s not enforced. A setter
can do whatever argument checking it wants.

“active” members also require a `type` entry: this is the return type
for the getter and the argument type for the setter.

The `circumference` field has access “member”; this means it is accessed
by member functions). The other alternatives are “function” (as for the
“methods” section above) and `field`.

The `radius` active member has access `field`: it means that the field
is accesed directly, with no argument checking. By default this is a
read-write binding, but by specifying `readonly: true`, this can be made
read-only. Note here that a shorthand `{...}` notation is used - this is
equivalent yaml to:

``` {.sourceCode .yaml}
radius:
  access: field
  type: double
```

That’s almost all the bits: there are a few other required bits for the
package header:

``` {.sourceCode .cpp}
#ifndef _README_H_
#define _README_H_

#include <RcppCommon.h>

class circle {
public:
  double radius;
  circle(double r) : radius(r) {}
  double area() const {
    return M_PI * radius * radius;
  }
  double circumference() const {
    return M_PI * 2 * radius;
  }
  void set_circumference(double c) {
    if (c < 0) {
      Rcpp::stop("Circumference must be positive");
    }
    radius = c / (2 * M_PI);
  }
};

#include <README/RcppR6_pre.hpp>

#include <README/RcppR6_post.hpp>

#endif
```

In addition to the class defnition above, there are a few extra bits: \*
header guards (optional, but probably going to be needed) \* including
the file `<README/RcppR6_pre.hpp>` - this will be added to the
`inst/include/README` directory when running RcppR6; it contains
prototypes for the `as` and `wrap` functions required to export types
from C++ to R (see the “extending Rcpp” vignette). - this needs to be
included after your classes have been *declared*, but may be included
before your classes have been *defined*. It must be included *after*
`<RcppCommon.h>` and *before* `<Rcpp.h>`. \* including the file
`- this will include the definition of the`as`and`wrap`functions, as well as`\`
(if it hasn’t already been included) and some support code needed by
RcppR6.

The `DESCRIPTION` file contains nothing special:

``` {.plain}
Package: README
Title: Code from the package README
Version: 0.1
Authors.R: "Rich FitzJohn <rich.fitzjohn@gmail.com> [aut, cre]"
Description: Code from the RcppR6 README.md file
Depends: R (>= 3.1.0)
License: CC0
```

and the NAMESPACE file is empty.

With everything in place, let’s go:

``` {.sourceCode .r}
RcppR6::install(path)
```

    ## Reading classes from /var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T//RtmpB2iQU3/file1d2eef1aa6b/README/inst/RcppR6_classes.yml
    ## DESCRIPTION: Adding dependency Rcpp in field LinkingTo
    ## DESCRIPTION: Adding dependency Rcpp in field Imports
    ## DESCRIPTION: Adding dependency R6 in field Imports
    ## /var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T//RtmpB2iQU3/file1d2eef1aa6b/README/DESCRIPTION: writing (changed)
    ## Installing file /var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T//RtmpB2iQU3/file1d2eef1aa6b/README/src/Makevars (new file)
    ## /var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T//RtmpB2iQU3/file1d2eef1aa6b/README/R/RcppR6.R: writing (new file)
    ## /var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T//RtmpB2iQU3/file1d2eef1aa6b/README/src/RcppR6.cpp: writing (new file)
    ## /var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T//RtmpB2iQU3/file1d2eef1aa6b/README/inst/include/README/RcppR6_pre.hpp: writing (new file)
    ## /var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T//RtmpB2iQU3/file1d2eef1aa6b/README/inst/include/README/RcppR6_post.hpp: writing (new file)
    ## /var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T//RtmpB2iQU3/file1d2eef1aa6b/README/inst/include/README/RcppR6_support.hpp: writing (new file)
    ## Compiling Rcpp attributes

Quite a few files have been added, and some of the existing files have
been updated

``` {.plain}
README
|-+= inst
| |-+= include
| | |-+= README
| | | |--= RcppR6_post.hpp
| | | |--= RcppR6_pre.hpp
| | | \--= RcppR6_support.hpp
| | \--= README.h
| \--= RcppR6_classes.yml
|-+= R
| |--= RcppExports.R
| \--= RcppR6.R
|-+= src
| |--= Makevars
| |--= RcppExports.cpp
| \--= RcppR6.cpp
|--= DESCRIPTION
\--= NAMESPACE
```

RcppR6 reads the DESCRIPTION and adds the required packages: the package
must import Rcpp and R6, and must include Rcpp in `LinkingTo:`. Note
that RcppR6 *does not appear anywhere* in the description: once RcppR6
has generated code, it is done and is not a dependency.

``` {.plain}
Package: README
Title: Code from the package README
Version: 0.1
Authors@R: "Rich FitzJohn <rich.fitzjohn@gmail.com> [aut, cre]"
Description: Code from the RcppR6 README.md file
Depends: R (>= 3.1.0)
License: CC0
LinkingTo: Rcpp
Imports: Rcpp, R6
```

Because `src/Makevars` was missing originally, it has been creted with
contents:

``` {.plain}
## -*- makefile -*-
PKG_CPPFLAGS += -I../inst/include/
```

(if it already existed it would have been left alone and you would have
to add this yourself).

The other files: `inst/include/README/RcppR6_pre.hpp`,
`inst/include/README/RcppR6_post.hpp`,
`inst/include/README/RcppR6_support.hpp`, `R/RcppR6.R` and
`src/RcppR6.R` contain boilerplate glue code, and the files
`R/RcppExports.R` and `src/RcppExports.cpp` contain the usual Rcpp
attributes generated code to support them. See the bottom of this file
for what is generated, if you are curious.

The package can now be compiled. I’m using `devtools::document` here
because the generated code includes enough roxygen hints to generate a
minimal `NAMESPACE` file:

``` {.sourceCode .r}
devtools::document(path)
```

    ## Updating README documentation
    ## Loading README
    ## Re-compiling README
    ## '/Library/Frameworks/R.framework/Resources/bin/R' --no-site-file  \
    ##   --no-environ --no-save --no-restore CMD INSTALL  \
    ##   '/private/var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T/RtmpB2iQU3/file1d2eef1aa6b/README'  \
    ##   --library='/var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T//RtmpB2iQU3/devtools_install_1d2e36c44b8f'  \
    ##   --no-R --no-data --no-help --no-demo --no-inst --no-docs --no-exec  \
    ##   --no-multiarch --no-test-load --preclean 
    ## 
    ## First time using roxygen2 4.0. Upgrading automatically...

    ## Writing NAMESPACE

The package can now be loaded:

``` {.sourceCode .r}
devtools::load_all(path)
```

    ## Loading README

and a circle object can be created:

``` {.sourceCode .r}
obj <- circle(1.0)
obj
```

    ## <circle>
    ##   Public:
    ##     .ptr: externalptr
    ##     area: function
    ##     circumference: active binding
    ##     initialize: function
    ##     radius: active binding

This object has class circle:

``` {.sourceCode .r}
class(obj)
```

    ## [1] "circle" "R6"

There’s a data member `.ptr`

``` {.sourceCode .r}
obj$.ptr
```

    ## <pointer: 0x7f85d067e9d0>

This is the actual external pointer object that holds a reference to the
underlying C++ class instance. It is not designed to be interacted with
directly. The `initialize` method is also not meant to be used directly:

``` {.sourceCode .r}
obj$initialize
```

    ## function(ptr) {
    ##         self$.ptr <- ptr
    ##       }
    ## <environment: 0x7f85d4a05ca8>

(this is used by the support code and why the objects are not created
with the usual R6 `circle$new()` syntax).

The one method and two active binding members are present in the class:
`area`, `circumference` and `radius`.

The area of a circle of radius 1 is of course pi

``` {.sourceCode .r}
obj$area()
```

    ## [1] 3.141593

``` {.sourceCode .r}
obj$area() - pi
```

    ## [1] 0

Because the radius is an active member, parentheses are not needed to
access it:

``` {.sourceCode .r}
obj$radius
```

    ## [1] 1

and it can be set as if it were a field:

``` {.sourceCode .r}
obj$radius <- 2
obj$radius
```

    ## [1] 2

``` {.sourceCode .r}
obj$area()
```

    ## [1] 12.56637

Similarly, the circumference can be set, routing through the
`set_circumference` function that converts to a radius:

``` {.sourceCode .r}
obj$circumference <- 1.0
obj$circumference
```

    ## [1] 1

``` {.sourceCode .r}
obj$radius
```

    ## [1] 0.1591549

and because that function has error checking in it, you can’t set
negative values:

``` {.sourceCode .r}
obj$circumference <- -1
```

    ## Error in eval(expr, envir, enclos): Circumference must be positive

Once set up, RcppR6 should be relatively cheap to run as it detects that
nothing has changed:

``` {.sourceCode .r}
system.time(RcppR6::RcppR6(path))
```

    ## Reading classes from /var/folders/g3/f648qz616xd2570h55vyvmx40000gn/T//RtmpB2iQU3/file1d2eef1aa6b/README/inst/RcppR6_classes.yml
    ## RcppR6 up to date
    ## Compiling Rcpp attributes

    ##    user  system elapsed 
    ##   0.004   0.001   0.005

<div id="contents-of-generated-files" class="section level1">

Contents of generated files:
============================

`inst/include/README/RcppR6_pre.hpp`:

``` {.sourceCode .cpp}
// Generated by RcppR6 (0.2.2): do not edit by hand
#ifndef _README_RCPPR6_PRE_HPP_
#define _README_RCPPR6_PRE_HPP_

#include <RcppCommon.h>


namespace README {
namespace RcppR6 {
template <typename T> class RcppR6;
}
}



namespace Rcpp {
template <typename T> SEXP wrap(const README::RcppR6::RcppR6<T>&);
namespace traits {
template <typename T> class Exporter<README::RcppR6::RcppR6<T> >;
}

template <> SEXP wrap(const circle&);
template <> circle as(SEXP);
}

#endif
```

`inst/include/README/RcppR6_post.hpp`:

``` {.sourceCode .cpp}
// Generated by RcppR6 (0.2.2): do not edit by hand
#ifndef _README_RCPPR6_POST_HPP_
#define _README_RCPPR6_POST_HPP_

#include <Rcpp.h>
#include <README/RcppR6_support.hpp>

namespace README {
namespace RcppR6 {
namespace traits {
template <> inline std::string   class_name_r<circle >() {return "circle";}
template <> inline std::string   package_name<circle >() {return "README";}
template <> inline std::string generator_name<circle >() {return ".R6_circle";}
}
}
}

namespace Rcpp {
template <typename T>
SEXP wrap(const README::RcppR6::RcppR6<T>& x) {
  return x.to_R6();
}

namespace traits {
template <typename T>
class Exporter<README::RcppR6::RcppR6<T> > {
public:
  Exporter(SEXP x) : obj(README::RcppR6::RcppR6<T>(x)) {}
  inline README::RcppR6::RcppR6<T> get() { return obj; }
private:
  README::RcppR6::RcppR6<T> obj;
};
}

template <> inline SEXP wrap(const circle& x) {
  return wrap(README::RcppR6::RcppR6<circle>(x));
}
template <> inline circle as(SEXP x) {
  return *(README::RcppR6::RcppR6<circle>(x));
}
}

#endif
```

`inst/include/README/RcppR6_support.hpp`:

``` {.sourceCode .cpp}
// Generated by RcppR6 (0.2.2): do not edit by hand -*-c++-*-
#ifndef _README_RCPPR6_SUPPORT_HPP_
#define _README_RCPPR6_SUPPORT_HPP_

// These functions are all used in RcppR6_post.hpp, and require Rcpp
// to be loaded.
//
// It's possible that this will move into the RcppR6_post.hpp file
// itself at some point.
#include <Rcpp.h>

namespace README {
namespace RcppR6 {

// Not quite traits, but should be close enough.  This is non-API!
namespace traits {
template <typename T>
std::string class_name_r() {
  Rcpp::stop("Unknown class");
  return ""; // never get here.
}
template <typename T>
std::string package_name() {
  Rcpp::stop("Unknown class");
  return ""; // never get here.
}
template <typename T>
std::string generator_name() {
  Rcpp::stop("Unknown class");
  return ""; // never get here.
}

template <typename T>
std::string class_name_r(const T&) {
  return class_name_r<T>();
}
template <typename T>
std::string package_name(const T&) {
  return package_name<T>();
}
template <typename T>
std::string generator_name(const T&) {
  return generator_name<T>();
}
}

// In parallel/contrast with Rcpp::is :)
//
// This will throw a *compile time* error if T is not a type known to
// RcppR6.  It will return false at runtime if x is not the required
// type.
//
// Note that this does not actually check that we inherit from R6.
// Strictly we should look for the classname, then from that position
// check that we hit R6.  But omelettes and eggs and all that.
//
// It would be nice to roll this into Rcpp::is, but I don't really see
// how to do that -- Rcpp::is mostly seems to use things in
// Rcpp::internal and I don't see any examples of extending things.
//
// Use this by doing:
//    README::RcppR6::is<mytype>(x)
template <typename T>
bool is(Rcpp::RObject x) {
  return x.inherits(traits::class_name_r<T>().c_str());
}

template <typename T>
void check_ptr_valid(Rcpp::XPtr<T> p) {
  T* test = p;
  if (test == NULL) {
    Rcpp::stop("Pointer is NULL");
  }
}

// This is absolutely basic, and does not do much more than XPtr.
// Differences are:
//   - pointer validity checking when an externalptr is recieved.
//   - knows what "type" of pointer it contains and checks this when
//     recieved
//   - can generate a special R6 object on return
//
// Possible improvements:
//   - the appropriate generator should really be a static member of
//     the class, which we generate only when it's not been
//     initialised yet.  That will save a few calls, but will take
//     care through a load/unload cycle.
//   - first-class access to *general* R6 classes would be preferable
//     to the dodgy 'find' call.
template <typename T>
class RcppR6 {
public:
  RcppR6(SEXP x) : ptr(ptr_from_R6(x)) {}
  RcppR6(const T& x) : ptr(new T(x), true) {}
  T& operator*() const {
    return *ptr;
  }
  inline operator T*(){ return (T*)(ptr); }
  T* operator->() const {
    return &(*ptr);
  }
  Rcpp::XPtr<T> ptr;
  // Convert from an R6 object from R:
  static Rcpp::XPtr<T> ptr_from_R6(Rcpp::RObject x) {
    if (is<T>(x)) {
      Rcpp::Environment xe = Rcpp::as<Rcpp::Environment>(x);
      Rcpp::XPtr<T> ptr = Rcpp::as<Rcpp::XPtr<T> >(xe[".ptr"]);
      check_ptr_valid<T>(ptr);
      return ptr;
    } else {
      Rcpp::stop("Expected an object of type R6 / " +
                 traits::class_name_r<T>());
      return Rcpp::as<Rcpp::XPtr<T> >(x); // Won't get here
    }
  }
  SEXP to_R6() const {
    const std::string packagename(traits::package_name<T>());
    const std::string generatorname(traits::generator_name<T>());
    Rcpp::Environment base("package:base");
    Rcpp::Function getNamespace = base["getNamespace"];
    Rcpp::Environment pkg = getNamespace(packagename);
    // TODO: need to deal with failure here (i.e. R_NilValue), or we
    // get a really hard to diagnose error message.
    Rcpp::Environment Generator = pkg[generatorname];
    Rcpp::Function Generator_new = Generator["new"];
    return Generator_new(ptr);
  }
};

}
}

#endif
```

`R/RcppR6.R`:

``` {.sourceCode .r}
## Generated by RcppR6: do not edit by hand
## Version: 0.2.2
## Hash: 4995ec3bd57f8c57da2095ae32863641

##' @importFrom Rcpp evalCpp
##' @importFrom R6 R6Class
##' @useDynLib README
NULL


`circle` <- function(radius) {
  circle__ctor(radius)
}
.R6_circle <-
  R6::R6Class(
    "circle",
    inherit=,
    portable=TRUE,
    public=list(
      .ptr=NULL,
      initialize = function(ptr) {
        self$.ptr <- ptr
      },
      area = function() {
        circle__area(self)
      }),
    active=list(
      circumference = function(value) {
        if (missing(value)) {
          circle__circumference__get(self)
        } else {
          circle__circumference__set(self, value)
        }
      },
      radius = function(value) {
        if (missing(value)) {
          circle__radius__get(self)
        } else {
          circle__radius__set(self, value)
        }
      }))
```

`R/RcppR6.R`:

``` {.sourceCode .cpp}
// Generated by RcppR6 (0.2.2): do not edit by hand
#include <README.h>

// [[Rcpp::export]]
circle circle__ctor(double radius) {
  return circle(radius);
}
// [[Rcpp::export]]
double circle__area(README::RcppR6::RcppR6<circle> obj_) {
  return obj_->area();
}
// [[Rcpp::export]]
double circle__circumference__get(README::RcppR6::RcppR6<circle> obj_) {
  return obj_->circumference();
}
// [[Rcpp::export]]
void circle__circumference__set(README::RcppR6::RcppR6<circle> obj_, double value) {
  obj_->set_circumference(value);
}

// [[Rcpp::export]]
double circle__radius__get(README::RcppR6::RcppR6<circle> obj_) {
  return obj_->radius;
}
// [[Rcpp::export]]
void circle__radius__set(README::RcppR6::RcppR6<circle> obj_, double value) {
  obj_->radius = value;
}
```

</div>
