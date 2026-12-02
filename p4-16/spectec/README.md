# P4-SpecTec specification

The mechanized P4-16 specification, written in SpecTec, and what is checked against it:

```
spec/            the specification, *.spectec
docs/p4/         AsciiDoc skeletons that the generated document splices the specification into
tests/p4/        P4 and STF corpora, with p4c as a submodule and excludes/ listing known failures
tests/speclang/  the specification printed at each stage
p4spectec/       the toolchain, a submodule of p4lang/p4-spectec
```

During the transition, `p4-16/spec/` remains the normative specification.

```shell
git submodule update --init p4-16/spectec/p4spectec p4-16/spectec/tests/p4/p4c
cd p4-16/spectec
make build                    # bin/p4spectec
make test PROFILE=ci          # what CI runs
make p4spec-release-html      # docs/p4/P4-16-spec-release.html
```

[p4spectec/README.md](https://github.com/kaist-plrg/p4-spectec/blob/main/README.md) documents the commands,
and [p4spectec/TESTING.md](https://github.com/kaist-plrg/p4-spectec/blob/main/TESTING.md) the tests.
A toolchain change goes to p4lang/p4-spectec first; a pull request here then moves the submodule.
