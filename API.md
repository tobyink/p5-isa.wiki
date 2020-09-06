Here's the API for extending isa.pm. It's not documented in the pod, which is more targeted at basic usage.

# Methods

## setup_for

If you wish to install isa-functions into a package use:

```perl
require isa;
'isa'->setup_for( $package, \%imports );
```

The `%imports` hash lists which functions to create; keys are function names, values are the class names that will be checked.

## subname_for

Converts class names to function names.

```perl
use feature 'say';
require isa;
say 'isa'->subname_for( 'Foo::Bar' );    # ==> "isa_Foo_Bar"
```

## generate_coderef

Given a classname, generates a coderef that will check its argument is a blessed object belonging to that class.

```perl
require isa;
my $coderef = 'isa'->generate_coderef( 'Foo::Bar' );
$coderef->( bless {}, 'Foo::Bar' );    # ==> true
$coderef->( bless {}, 'Foo::Baz' );    # ==> false
```

## failed_expectation

Used by `setup_for` to output error messages.

# Constants

## isa::HAS_XS

True iff isa.pm has detected Type::Tiny::XS is installed and fast XS checks are available.

## isa::HAS_MOUSE

True iff isa.pm has detected Mouse::XS is installed, and can use it for fast XS checks. (If `HAS_XS` is true, isa.pm won't attempt to load Mouse, so `HAS_MOUSE` will be false unless Mouse was already loaded before isa.pm was loaded.)

## isa::HAS_NATIVE

True iff isa.pm has detected it's running on Perl 5.32+ and it can internally use the native `isa` operator.

If all of the above are false, isa.pm will automatically load Scalar::Util and use its `blessed` function along with a standard `isa` method call to perform a slightly slower check.