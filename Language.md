The language is an extended subset of [Haskell 2010](https://www.haskell.org/onlinereport/haskell2010/).

Differences:
 * Kind variables need an explicit `forall`.
 * Extensions are always enabled, with the only exception being `CPP`.
 * Data type contexts are not supported.
 * `main` in the top module given to `mhs` serves at the program entry point.
 * Many things that should be an error (but which are mostly harmless) are not reported.
 * Text file I/O always uses UTF8, as does the source code.
 * The `BangPatterns` extension is parsed, but only effective at the a top level `let`/`where`.
 * More differences that I don't remember right now.

Mutually recursive modules are allowed the same way as with GHC, using `.hs-boot` files.

# Extensions

The following extensions are supported:
* [AllowAmbiguousTypes](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/ambiguous_types.html#extension-AllowAmbiguousTypes)
* [BangPatterns](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/strict.html#extension-BangPatterns)
* [BinaryLiterals](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/binary_literals.html#extension-BinaryLiterals)
* [BlockArguments](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/block_arguments.html#extension-BlockArguments)
* [CApiFFI](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/ffi.html#extension-CApiFFI)
* [ConstrainedClassMethods](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/constrained_class_methods.html#extension-ConstrainedClassMethods)
* [ConstraintKinds](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/constraint_kind.html#extension-ConstraintKinds)
* [CPP](https://downloads.haskell.org/ghc/latest/docs/users_guide/phases.html#extension-CPP)
* [DefaultSignatures](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/default_signatures.html#extension-DefaultSignatures)
* [DeriveAnyClass](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/derive_any_class.html#extension-DeriveAnyClass)
* [DeriveDataTypeable](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/deriving_extra.html#extension-DeriveDataTypeable)
* [DeriveFoldable](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/deriving_extra.html#extension-DeriveFoldable)
* [DeriveFunctor](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/deriving_extra.html#extension-DeriveFunctor)
* [DeriveTraversable](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/deriving_extra.html#extension-DeriveTraversable)
* [DerivingStrategies](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/deriving_strategies.html#extension-DerivingStrategies)
* [DerivingVia](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/deriving_via.html#extension-DerivingVia)
* [DisambiguateRecordFields](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/disambiguate_record_fields.html#extension-DisambiguateRecordFields)
* [DoAndIfThenElse](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/doandifthenelse.html#extension-DoAndIfThenElse)
* [DuplicateRecordFields](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/duplicate_record_fields.html#extension-DuplicateRecordFields)
* [EmptyCase](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/empty_case.html#extension-EmptyCase)
* [EmptyDataDecls](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/nullary_types.html#extension-EmptyDataDecls)
* [EmptyDataDeriving](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/empty_data_deriving.html#extension-EmptyDataDeriving)
* [ExistentialQuantification](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/existential_quantification.html#extension-ExistentialQuantification)
* [ExplicitForAll](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/explicit_forall.html#extension-ExplicitForAll)
* [ExplicitNamespaces](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/explicit_namespaces.html#extension-ExplicitNamespaces)
* [ExtendedDefaultRules](https://downloads.haskell.org/ghc/latest/docs/users_guide/ghci.html#extension-ExtendedDefaultRules)
* ExtraInstanceBindings
* [FlexibleContexts](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/flexible_contexts.html#extension-FlexibleContexts)
* [FlexibleInstances](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/instances.html#extension-FlexibleInstances)
* [FunctionalDependencies](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/functional_dependencies.html#extension-FunctionalDependencies)
* [GADTs](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/gadt.html#extension-GADTs)
* [GADTSyntax](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/gadt_syntax.html#extension-GADTSyntax)
* [GeneralisedNewtypeDeriving](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/newtype_deriving.html#extension-GeneralisedNewtypeDeriving)
* [ImportQualifiedPost](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/import_qualified_post.html#extension-ImportQualifiedPost)
* ImportShadowing
* [IncoherentInstances](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/instances.html#extension-IncoherentInstances)
* [InstanceSigs](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/instances.html#extension-InstanceSigs)
* [KindSignatures](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/kind_signatures.html#extension-KindSignatures)
* [LambdaCase](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/lambda_case.html#extension-LambdaCase)
* [LiberalTypeSynonyms](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/liberal_type_synonyms.html#extension-LiberalTypeSynonyms)
* [MagicHash](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/magic_hash.html#extension-MagicHash)
* [MultilineStrings](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/multiline_strings.html#extension-MultilineStrings)
* [MultiParamTypeClasses](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/multi_param_type_classes.html#extension-MultiParamTypeClasses)
* [MultiWayIf](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/multiway_if.html#extension-MultiWayIf)
* [NamedDefaults](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/named_defaults.html#extension-NamedDefaults)
* [NamedFieldPuns](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/record_puns.html#extension-NamedFieldPuns)
* [NegativeLiterals](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/negative_literals.html#extension-NegativeLiterals)
* [NoDatatypeContexts](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/datatype_contexts.html#extension-DatatypeContexts)
* [NondecreasingIndentation](https://downloads.haskell.org/ghc/latest/docs/users_guide/bugs.html#extension-NondecreasingIndentation)
* [NoStarIsType](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/poly_kinds.html#extension-StarIsType)
* [NumericUnderscores](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/numeric_underscores.html#extension-NumericUnderscores)
* [OrPatterns](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/or_patterns.html#extension-OrPatterns)
* [OverlappingInstances](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/instances.html#extension-OverlappingInstances)
* [OverloadedRecordDot](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/overloaded_record_dot.html#extension-OverloadedRecordDot)
* [OverloadedRecordUpdate](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/overloaded_record_update.html#extension-OverloadedRecordUpdate)
* [OverloadedStrings](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/overloaded_strings.html#extension-OverloadedStrings)
* [PatternSynonyms](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/pattern_synonyms.html#extension-PatternSynonyms)
* [PolyKinds](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/poly_kinds.html#extension-PolyKinds)
* PolymorphicComponents
* [PostfixOperators](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/rebindable_syntax.html#extension-PostfixOperators)
* [QualifiedDo](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/qualified_do.html#extension-QualifiedDo)
* [RankNTypes](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/rank_polymorphism.html#extension-RankNTypes)
* [RecordWildCards](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/record_wildcards.html#extension-RecordWildCards)
* [RecursiveDo](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/recursive_do.html#extension-RecursiveDo) (without optimal `mdo` desugaring)
* [RequiredTypeArguments](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/required_type_arguments.html#extension-RequiredTypeArguments)
* [ScopedTypeVariables](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/scoped_type_variables.html#extension-ScopedTypeVariables)
* [StandaloneDeriving](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/standalone_deriving.html#extension-StandaloneDeriving)
* [StandaloneKindSignatures](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/poly_kinds.html#extension-StandaloneKindSignatures)
* [TupleSections](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/tuple_sections.html#extension-TupleSections) (only pairs right now)
* [TypeApplications](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/type_applications.html#extension-TypeApplications)
* TypeLits
* [TypeOperators](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/type_operators.html#extension-TypeOperators)
* [TypeSynonymInstances](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/instances.html#extension-TypeSynonymInstances)
* [UndecidableInstances](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/instances.html#extension-UndecidableInstances)
* [UndecidableSuperClasses](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/undecidable_super_classes.html#extension-UndecidableSuperClasses)
* [UnicodeSyntax](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/unicode_syntax.html#extension-UnicodeSyntax)
* [ViewPatterns](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/view_patterns.html#extension-ViewPatterns)

## Records

MicroHs implements the record dot extensions,
so accessing a field `a` in record `r` is written `r.a`, as well as the usual `a r`.
The former is overloaded and can access any `a` field, whereas the latter is the usual monomorphic field selector.
Updating a field has the usual Haskell syntax `r{ a = e }`, but the type is overloaded so this can update the `a` field in any record.
The typeclasses `HasField` and `SetField` capture this.
`HasField "name" rec ty` expresses that the record type `rec` has a field `name` with type `ty` that can be extracted with `getField`.
`SetField "name" rec ty` expresses that the record type `rec` has a field `name` with type `ty` that can be set with `setField`.

Record updates can also update nested fields, e.g., `r{ a.b.c = e }`.  Note that this will not easily work in GHC, since GHC does not
fully implement `OverloadedRecordUpdate`.  When GHC decides how to do it, MicroHs will follow suit.

Note that record updates cannot change the type of polymorphic fields.

# Standard library modules

This table provides an overview of which standard library modules are report compliant.

| Module                 | Report compliant          | Comment                                                 |
| ---------------------- | ------------------------: | --------------------------------------------------------|
| Prelude                | yes<sup>[1](#note1)</sup> | missing `catch` (as in GHC)                             |
| Control.Monad          | yes<sup>[1](#note1)</sup> | `fail` not in `Monad` (as in GHC)                       |
| Data.Array             |                       yes | part of `array-mhs`                                     |
| Data.Bits              |                       yes |                                                         |
| Data.Char              |                        no | missing `lexLitChar`, `readLitChar` (see commit [`b7370759bfb726d997ac238123de5ff6d38c4aa5`](https://github.com/augustss/MicroHs/commit/b7370759bfb726d997ac238123de5ff6d38c4aa5)) |
| Data.Complex           | yes<sup>[1](#note1)</sup> | no datatype context, `instance (RealFloat a) => Show a` |
| Data.Int               |                       yes |                                                         |
| Data.Ix                |                       yes |                                                         |
| Data.List              |                       yes |                                                         |
| Data.Maybe             |                       yes |                                                         |
| Data.Ratio             |                       yes |                                                         |
| Data.Word              |                       yes |                                                         |
| Foreign                |                       yes |                                                         |
| Foreign.C              |                       yes |                                                         |
| Foreign.C.Error        |                       yes |                                                         |
| Foreign.C.String       |                        no | missing functions (in particular `CWString` related)    |
| Foreign.C.Types        |                        no | missing/wrong instances                                 |
| Foreign.ForeignPtr     |                        no | missing `FinalizerEnvPtr`, `newForeignPtrEnv`, `addForeignPtrFinalizerEnv`. `finalizeForeignPtr`, `unsafeForeignPtrToPtr` |
| Foreign.Marshal        |                       yes |                                                         |
| Foreign.Marshal.Alloc  |                       yes |                                                         |
| Foreign.Marshal.Array  |                       yes |                                                         |
| Foreign.Marshal.Error  | yes<sup>[1](#note1)</sup> | `void :: Functor f => f a -> f ()`                      |
| Foreign.Marshal.Utils  |                       yes |                                                         |
| Foreign.Ptr            |                       yes | `freeHaskellFunPtr` does nothing                        |
| Foreign.StablePtr      |                       yes |                                                         |
| Foreign.Storable       |                       yes |                                                         |
| Numeric                |                       yes |                                                         |
| System.Environment     |                       yes |                                                         |
| System.Exit            |                       yes |                                                         |
| System.IO              |                        no | missing functions<sup>[2](#note2)</sup>, missing types<sup>[3](#note3)</sup>, missing `IOMode` instances |
| System.IO.Error        | yes<sup>[1](#note1)</sup> | renamed `catch`, `try` to `catchIOError`, `tryIOError` (as in GHC) |

<a name="note1">1.</a> not quite, but close enough, see comment

<a name="note2">2.</a> `hFileSize`, `hSetFileSize`, `hIsEOF`, `hGetPosn`, `hSetPosn`, `hSeek`, `hTell`, `hIsOpen`, `hIsClosed`, `hIsReadable`, `hIsWritable`, `hIsSeekable`, `hSetEcho`, `hGetEcho`, `hShow`, `hWaitForInput`, `hReady`, `hPrint`

<a name="note3">3.</a> `HandlePosn`, `SeekMode`