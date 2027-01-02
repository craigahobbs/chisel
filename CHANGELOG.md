# Changelog

## 2.7.0 (2027-01-02)

- [3b1904d](https://github.com/craigahobbs/chisel/commit/3b1904d) - request URLs match only the decoded URL path - a request URL that is a raw WSGI path, such as "/cafÃ©" for "/café", no longer matches

## 2.6.17 (2027-01-02)

- [24a7fc6](https://github.com/craigahobbs/chisel/commit/24a7fc6) - Context.reconstruct_url encodes non-ASCII paths correctly - "/caf%C3%A9" was reconstructed as "/caf%C3%83%C2%A9"

- [2f549fd](https://github.com/craigahobbs/chisel/commit/2f549fd) - URL arguments are decoded once, as UTF-8 - "/doc/café" passed "cafÃ©", and "/doc/a%2541" passed "aA" instead of "a%41"; request URLs with non-ASCII characters match

## 2.6.16 (2026-12-30)

- [9e9d7bd](https://github.com/craigahobbs/chisel/commit/9e9d7bd) - update markdown-up tarball \(markdown-up 5.4.6, BareScript 5.3.3, PicoVox 2.0.15\)

- [bd1659f](https://github.com/craigahobbs/chisel/commit/bd1659f) - fix the documentation request links in the API docs - the example application's address and its vName variable

## 2.6.15 (2026-12-21)

- [909b58b](https://github.com/craigahobbs/chisel/commit/909b58b) - update markdown-up tarball \(markdown-up 5.4.5, BareScript 5.3.2, PicoVox 2.0.13\)

## 2.6.14 (2026-12-17)

- [aa26a8f](https://github.com/craigahobbs/chisel/commit/aa26a8f) - update markdown-up tarball \(markdown-up 5.4.5, PicoVox 2.0.13\)

## 2.6.13 (2026-12-17)

- [050875d](https://github.com/craigahobbs/chisel/commit/050875d) - update markdown-up tarball \(markdown-up 5.4.4, PicoVox 2.0.13\)

## 2.6.12 (2026-12-16)

- [db3c8fb](https://github.com/craigahobbs/chisel/commit/db3c8fb) - update markdown-up tarball \(markdown-up 5.4.4, PicoVox 2.0.12\)

## 2.6.11 (2026-12-15)

- [6c9a994](https://github.com/craigahobbs/chisel/commit/6c9a994) - update markdown-up tarball \(markdown-up 5.4.3, PicoVox 2.0.12\)

## 2.6.10 (2026-12-15)

- [ca57531](https://github.com/craigahobbs/chisel/commit/ca57531) - update markdown-up tarball \(markdown-up 5.4.2, PicoVox 2.0.12\)

## 2.6.9 (2026-12-15)

- [c5b9caf](https://github.com/craigahobbs/chisel/commit/c5b9caf) - update markdown-up tarball \(markdown-up 5.4.1, PicoVox 2.0.11\)

## 2.6.8 (2026-12-11)

- [0178355](https://github.com/craigahobbs/chisel/commit/0178355) - update markdown-up tarball \(markdown-up 5.4.1, PicoVox 2.0.10\)

## 2.6.7 (2026-12-11)

- [bebda37](https://github.com/craigahobbs/chisel/commit/bebda37) - update markdown-up tarball \(markdown-up 5.4.1, PicoVox 2.0.9\)

## 2.6.6 (2026-12-11)

- [73b6862](https://github.com/craigahobbs/chisel/commit/73b6862) - update markdown-up tarball \(markdown-up 5.4.0, PicoVox 2.0.9\)

## 2.6.5 (2026-12-11)

- [da2e72b](https://github.com/craigahobbs/chisel/commit/da2e72b) - update markdown-up tarball \(markdown-up 5.3.1, PicoVox 2.0.9\)

## 2.6.4 (2026-12-10)

- [b35f422](https://github.com/craigahobbs/chisel/commit/b35f422) - update markdown-up tarball \(markdown-up 5.3.1, PicoVox 2.0.8\)

## 2.6.3 (2026-12-08)

- [6131480](https://github.com/craigahobbs/chisel/commit/6131480) - update markdown-up tarball \(markdown-up 5.3.1, PicoVox 2.0.7\)

## 2.6.2 (2026-12-08)

- [d3eb125](https://github.com/craigahobbs/chisel/commit/d3eb125) - update markdown-up tarball \(markdown-up 5.3.1, PicoVox 2.0.6\)

## 2.6.1 (2026-11-25)

- [1ac37ff](https://github.com/craigahobbs/chisel/commit/1ac37ff) - update markdown-up tarball \(markdown-up 5.3.1\)

## 2.6.0 (2026-11-25)

- [7bb5d58](https://github.com/craigahobbs/chisel/commit/7bb5d58) - update markdown-up tarball \(markdown-up 5.3.0\)

## 2.5.4 (2026-11-24)

- [2abcb23](https://github.com/craigahobbs/chisel/commit/2abcb23) - update markdown-up tarball \(markdown-up 5.2.2\)

## 2.5.3 (2026-11-18)

- [0d869c0](https://github.com/craigahobbs/chisel/commit/0d869c0) - update markdown-up tarball \(bare-script 5.2.3\)

## 2.5.2 (2026-10-10)

- [2489083](https://github.com/craigahobbs/chisel/commit/2489083) - update markdown-up tarball \(bare-script 5.2.1\)

## 2.5.1 (2026-10-09)

- [cbdd364](https://github.com/craigahobbs/chisel/commit/cbdd364) - replace the chisel doc app with BareScript's wsgiAPIDoc.bare - doc APIs move to docIndex/docRequest

## 2.5.0 (2026-10-09)

- [7a2425e](https://github.com/craigahobbs/chisel/commit/7a2425e) - update markdown-up tarball \(bare-script 5.2\)

## 2.4.15 (2026-10-04)

- [4f58c93](https://github.com/craigahobbs/chisel/commit/4f58c93) - update markdown-up tarball \(bare-script 5.1.17\)

## 2.4.14 (2026-10-02)

- [83f94d4](https://github.com/craigahobbs/chisel/commit/83f94d4) - update markdown-up tarball \(bare-script 5.1.16\)

## 2.4.13 (2026-10-01)

- [c6a02ce](https://github.com/craigahobbs/chisel/commit/c6a02ce) - update markdown-up tarball \(bare-script 5.1.15\)

## 2.4.12 (2026-09-30)

- [a28a67b](https://github.com/craigahobbs/chisel/commit/a28a67b) - update markdown-up tarball \(bare-script 5.1.14\)

## 2.4.11 (2026-09-14)

- [a3cef25](https://github.com/craigahobbs/chisel/commit/a3cef25) - update markdown-up tarball \(bare-script 5.1.13\)

## 2.4.10 (2026-09-12)

- [12fa05b](https://github.com/craigahobbs/chisel/commit/12fa05b) - update markdown-up tarball \(bare-script 5.1.12\)

## 2.4.9 (2026-09-12)

- [d0fd565](https://github.com/craigahobbs/chisel/commit/d0fd565) - update markdown-up tarball \(bare-script 5.1.11\)

## 2.4.8 (2026-09-05)

- [4cac749](https://github.com/craigahobbs/chisel/commit/4cac749) - update markdown-up tarball \(bare-script 5.1.10\)

## 2.4.7 (2026-09-04)

- [b1afbee](https://github.com/craigahobbs/chisel/commit/b1afbee) - update markdown-up tarball \(bare-script 5.1.9\)

## 2.4.6 (2026-09-04)

- [76c9ccf](https://github.com/craigahobbs/chisel/commit/76c9ccf) - update markdown-up tarball \(bare-script 5.1.8\)

## 2.4.5 (2026-09-04)

- [5daca96](https://github.com/craigahobbs/chisel/commit/5daca96) - update markdown-up tarball \(bare-script 5.1.7\)

## 2.4.4 (2026-08-31)

- [ab0e461](https://github.com/craigahobbs/chisel/commit/ab0e461) - update markdown-up tarball \(bare-script 5.1.6\)

## 2.4.3 (2026-08-31)

- [598885b](https://github.com/craigahobbs/chisel/commit/598885b) - update markdown-up tarball \(bare-script 5.1.5\)

## 2.4.2 (2026-08-31)

- [798164f](https://github.com/craigahobbs/chisel/commit/798164f) - bare-script 5.1.4

## 2.4.1 (2026-08-31)

- [b3471fd](https://github.com/craigahobbs/chisel/commit/b3471fd) - bare-script 5.1.4

## 2.4.0 (2026-08-18)

- [4fb681a](https://github.com/craigahobbs/chisel/commit/4fb681a) - request handling correctness, performance, and API hardening

## 2.3.2 (2026-08-06)

- [01362e2](https://github.com/craigahobbs/chisel/commit/01362e2) - update markdown-up tarball \(bare-script 5.1.3\)

## 2.3.1 (2026-08-06)

- [218f760](https://github.com/craigahobbs/chisel/commit/218f760) - migrate package metadata from setup.cfg to pyproject.toml

## 2.3.0 (2026-08-04)

- [bd0bbd0](https://github.com/craigahobbs/chisel/commit/bd0bbd0) - bare-script 5.1

## 2.2.1 (2026-07-30)

- [bd971c6](https://github.com/craigahobbs/chisel/commit/bd971c6) - update markdown-up tarball \(bare-script 5.0.3\)

- [3fe75e2](https://github.com/craigahobbs/chisel/commit/3fe75e2) - cleanup barescript includes

## 2.2.0 (2026-07-29)

- [5c3d73d](https://github.com/craigahobbs/chisel/commit/5c3d73d) - update markdown-up tarball \(bare-script 5.0.0\)

## 2.1.2 (2026-07-14)

- [87d1fae](https://github.com/craigahobbs/chisel/commit/87d1fae) - update markdown-up tarball \(schema-markdown 1.3.1\)

## 2.1.1 (2026-07-13)

- [692eaf2](https://github.com/craigahobbs/chisel/commit/692eaf2) - update markdown-up tarball \(markdown-up 4.2\)

## 2.1.0 (2026-07-13)

- [2394699](https://github.com/craigahobbs/chisel/commit/2394699) - schema-markdown 1.3

## 2.0.26 (2026-07-13)

- [7e8c9c5](https://github.com/craigahobbs/chisel/commit/7e8c9c5) - tighten scheme-markdown dependency

## 2.0.25 (2026-06-29)

- [6ba499e](https://github.com/craigahobbs/chisel/commit/6ba499e) - update markdown-up tarball \(bare-script 4.2.10\)

## 2.0.24 (2026-06-29)

- [ba405d3](https://github.com/craigahobbs/chisel/commit/ba405d3) - update markdown-up tarball \(bare-script 4.2.9\)

## 2.0.23 (2026-06-22)

- [70abbf6](https://github.com/craigahobbs/chisel/commit/70abbf6) - update markdown-up tarball \(bare-script 4.2.8\)

## 2.0.22 (2026-06-14)

- [a8dcc1f](https://github.com/craigahobbs/chisel/commit/a8dcc1f) - update markdown-up tarball \(element-model 1.2.4\)

## 2.0.21 (2026-06-12)

- [64b218d](https://github.com/craigahobbs/chisel/commit/64b218d) - update markdown-up tarball \(bare-script 4.2.7\)

## 2.0.20 (2026-06-09)

- [d3e65ed](https://github.com/craigahobbs/chisel/commit/d3e65ed) - update markdown-up tarball \(bare-script 4.2.3\)

## 2.0.19 (2026-06-04)

- [1baec3c](https://github.com/craigahobbs/chisel/commit/1baec3c) - update markdown-up tarball \(bare-script 4.2.2\)

## 2.0.18 (2026-05-27)

- [a4259ad](https://github.com/craigahobbs/chisel/commit/a4259ad) - update markdown-up tarball \(markdown-up 4.1.1\)

## 2.0.17 (2026-05-26)

- [9b9586c](https://github.com/craigahobbs/chisel/commit/9b9586c) - update markdown-up tarball \(markdown-up 4.1.0\)

## 2.0.16 (2026-05-23)

- [1112667](https://github.com/craigahobbs/chisel/commit/1112667) - update markdown-up tarball \(markdown-up 4.0.3\)

## 2.0.15 (2026-05-23)

- [6d3eb80](https://github.com/craigahobbs/chisel/commit/6d3eb80) - update markdown-up tarball \(bare-script 4.1.11\)

## 2.0.14 (2026-05-22)

- [08ce3a4](https://github.com/craigahobbs/chisel/commit/08ce3a4) - update markdown-up tarball \(bare-script 4.1.10\)

## 2.0.13 (2026-05-22)

- [cb2c683](https://github.com/craigahobbs/chisel/commit/cb2c683) - update markdown-up tarball \(bare-script 4.1.9\)

## 2.0.12 (2026-05-22)

- [a4a0331](https://github.com/craigahobbs/chisel/commit/a4a0331) - update markdown-up tarball \(bare-script 4.1.8\)

## 2.0.11 (2026-05-22)

- [1bebcfd](https://github.com/craigahobbs/chisel/commit/1bebcfd) - update markdown-up tarball \(bare-script 4.1.7\)

## 2.0.10 (2026-05-22)

- [ff4c736](https://github.com/craigahobbs/chisel/commit/ff4c736) - update markdown-up tarball \(bare-script 4.1.6\)

## 2.0.9 (2026-05-21)

- [2740e05](https://github.com/craigahobbs/chisel/commit/2740e05) - update markdown-up tarball \(bare-script 4.1.5\)

## 2.0.8 (2026-05-20)

- [b91a116](https://github.com/craigahobbs/chisel/commit/b91a116) - update markdown-up tarball \(bare-script 4.1.4\)

## 2.0.7 (2026-05-15)

- [322d14d](https://github.com/craigahobbs/chisel/commit/322d14d) - update markdown-up tarball \(bare-script 4.1.3\)

## 2.0.6 (2026-05-15)

- [7a5bfea](https://github.com/craigahobbs/chisel/commit/7a5bfea) - update markdown-up tarball \(bare-script 4.1.2\)

## 2.0.5 (2026-05-14)

- [5ac982b](https://github.com/craigahobbs/chisel/commit/5ac982b) - update markdown-up tarball \(bare-script 4.1.1\)

## 2.0.4 (2026-05-13)

- [643e848](https://github.com/craigahobbs/chisel/commit/643e848) - update markdown-up tarball \(markdown-up 4.0.1\)

## 2.0.3 (2026-04-25)

- [af35adf](https://github.com/craigahobbs/chisel/commit/af35adf) - update markdown-up tarball \(bare-script 4.0.3\)

## 2.0.2 (2026-04-24)

- [a050171](https://github.com/craigahobbs/chisel/commit/a050171) - update markdown-up tarball \(bare-script 4.0.2\)

## 2.0.1 (2026-04-23)

- [457b0b3](https://github.com/craigahobbs/chisel/commit/457b0b3) - update markdown-up html stubs

## 2.0.0 (2026-04-23)

- [086b9d6](https://github.com/craigahobbs/chisel/commit/086b9d6) - update markdown-up tarball \(markdown-up 4.0\)

## 1.9.28 (2026-04-07)

- [4ddbbee](https://github.com/craigahobbs/chisel/commit/4ddbbee) - update markdown-up tarball \(bare-script 3.8.23\)

## 1.9.27 (2026-04-03)

- [b26af8b](https://github.com/craigahobbs/chisel/commit/b26af8b) - update markdown-up tarball \(bare-script 3.8.21\)

## 1.9.26 (2026-03-18)

- [ba7cb9b](https://github.com/craigahobbs/chisel/commit/ba7cb9b) - update markdown-up tarball \(bare-script 3.8.20\)

## 1.9.25 (2026-03-17)

- [0e24827](https://github.com/craigahobbs/chisel/commit/0e24827) - update markdown-up tarball \(bare-script 3.8.19\)

## 1.9.24 (2026-01-26)

- [b36331e](https://github.com/craigahobbs/chisel/commit/b36331e) - update markdown-up tarball \(bare-script 3.8.18\)

## 1.9.23 (2026-01-08)

- [7cf54b0](https://github.com/craigahobbs/chisel/commit/7cf54b0) - update markdown-up tarball \(markdown-up 3.12.2\)

## 1.9.22 (2026-01-08)

- [08f2dcc](https://github.com/craigahobbs/chisel/commit/08f2dcc) - update markdown-up tarball \(bare-script 3.8.17\)

## 1.9.21 (2025-12-18)

- [31f9b77](https://github.com/craigahobbs/chisel/commit/31f9b77) - update markdown-up tarball \(bare-script 3.8.16\)

## 1.9.20 (2025-12-15)

- [501a3de](https://github.com/craigahobbs/chisel/commit/501a3de) - update markdown-up tarball \(bare-script 3.8.15\)

## 1.9.19 (2025-12-11)

- [ff6d66b](https://github.com/craigahobbs/chisel/commit/ff6d66b) - update markdown-up tarball \(bare-script 3.8.14\)

- [12031f2](https://github.com/craigahobbs/chisel/commit/12031f2) - chisel 1.9.18

## 1.9.18 (2025-12-02)

- [4c83313](https://github.com/craigahobbs/chisel/commit/4c83313) - update markdown-up tarball \(bare-script 3.8.13\)

## 1.9.17 (2025-11-24)

- [24c361a](https://github.com/craigahobbs/chisel/commit/24c361a) - update markdown-up tarball \(bare-script 3.8.11\)

## 1.9.16 (2025-11-21)

- [59be001](https://github.com/craigahobbs/chisel/commit/59be001) - update markdown-up tarball \(markdown-model 2.2.18\)

## 1.9.15 (2025-11-21)

- [aa4ec46](https://github.com/craigahobbs/chisel/commit/aa4ec46) - update markdown-up tarball \(schema-markdown 1.2.12\)

## 1.9.14 (2025-11-21)

- [7f43931](https://github.com/craigahobbs/chisel/commit/7f43931) - cleanup markdown-up stubs

## 1.9.13 (2025-11-21)

- [26e30cf](https://github.com/craigahobbs/chisel/commit/26e30cf) - update markdown-up tarball \(markdown-up 3.12.1\)

## 1.9.12 (2025-11-20)

- [f584da6](https://github.com/craigahobbs/chisel/commit/f584da6) - chisel documentation application use schemaDoc.bare

## 1.9.11 (2025-11-19)

- [2bf4e4f](https://github.com/craigahobbs/chisel/commit/2bf4e4f) - update markdown-up tarball \(bare-script 3.8.9\)

## 1.9.10 (2025-11-19)

- [3fad0f0](https://github.com/craigahobbs/chisel/commit/3fad0f0) - update markdown-up tarball \(bare-script 3.8.8\)

## 1.9.9 (2025-11-18)

- [ad6f790](https://github.com/craigahobbs/chisel/commit/ad6f790) - update markdown-up tarball \(bare-script 3.8.7\)

## 1.9.8 (2025-11-14)

- [5548cfb](https://github.com/craigahobbs/chisel/commit/5548cfb) - update markdown-up tarball \(bare-script 3.8.6\)

## 1.9.7 (2025-11-14)

- [9e1ecf1](https://github.com/craigahobbs/chisel/commit/9e1ecf1) - update markdown-up tarball \(markdown-model 2.2.17\)

## 1.9.6 (2025-11-13)

- [80169c3](https://github.com/craigahobbs/chisel/commit/80169c3) - update markdown-up tarball \(markdown-model 2.2.16\)

## 1.9.5 (2025-11-06)

- [d9a139e](https://github.com/craigahobbs/chisel/commit/d9a139e) - update markdown-up tarball \(bare-script 3.8.5\)

## 1.9.4 (2025-11-06)

- [11c5d29](https://github.com/craigahobbs/chisel/commit/11c5d29) - update markdown-up tarball \(bare-script 3.8.4\)

## 1.9.3 (2025-11-06)

- [542fc62](https://github.com/craigahobbs/chisel/commit/542fc62) - update markdown-up tarball \(bare-script 3.8.3\)

## 1.9.2 (2025-11-05)

- [f2bc2b0](https://github.com/craigahobbs/chisel/commit/f2bc2b0) - update markdown-up tarball \(bare-script 3.8.2\)

## 1.9.1 (2025-10-30)

- [ac9fd8f](https://github.com/craigahobbs/chisel/commit/ac9fd8f) - update markdown-up tarball \(bare-script 3.8.1\)

## 1.9.0 (2025-10-29)

- [c41a0c6](https://github.com/craigahobbs/chisel/commit/c41a0c6) - updates for bare-script 3.8

- [0cbf5a2](https://github.com/craigahobbs/chisel/commit/0cbf5a2) - update for bare-script 3.8

- [bc5a465](https://github.com/craigahobbs/chisel/commit/bc5a465) - update markdown-up tarball \(bare-script 3.8\)

## 1.8.6 (2025-10-23)

- [51f11b8](https://github.com/craigahobbs/chisel/commit/51f11b8) - update markdown-up tarball

## 1.8.5 (2025-10-23)

- [770e13a](https://github.com/craigahobbs/chisel/commit/770e13a) - update markdown-up tarball \(bare-script 3.7.6\)

- [67d55aa](https://github.com/craigahobbs/chisel/commit/67d55aa) - use string escapes

## 1.8.4 (2025-10-22)

- [5cc435b](https://github.com/craigahobbs/chisel/commit/5cc435b) - update markdown-up tarball

## 1.8.3 (2025-10-21)

- [6a6366a](https://github.com/craigahobbs/chisel/commit/6a6366a) - update markdown-up tarball \(bare-script 3.7.4\)

## 1.8.2 (2025-10-21)

- [29709a8](https://github.com/craigahobbs/chisel/commit/29709a8) - update markdown-up tarball

## 1.8.1 (2025-10-20)

- [7696248](https://github.com/craigahobbs/chisel/commit/7696248) - use barescript object syntax

- [02db8d6](https://github.com/craigahobbs/chisel/commit/02db8d6) - update markdown-up tarball \(markdown-up 3.11.1\)

## 1.8.0 (2025-10-18)

- [4958459](https://github.com/craigahobbs/chisel/commit/4958459) - update markdown-up tarball

## 1.7.1 (2025-10-16)

- [c4d1a68](https://github.com/craigahobbs/chisel/commit/c4d1a68) - markdown-up 3.10.1

## 1.7.0 (2025-10-15)

- [7234835](https://github.com/craigahobbs/chisel/commit/7234835) - enable coverage for doc app tests

## 1.6.15 (2025-09-26)

- [1755d73](https://github.com/craigahobbs/chisel/commit/1755d73) - update markdown-up tarball \(fix numberParseInt issues\)

## 1.6.14 (2025-09-26)

- [ca6143b](https://github.com/craigahobbs/chisel/commit/ca6143b) - update markdown-up tarb all \(update help link\)

## 1.6.13 (2025-09-25)

- [40f48cb](https://github.com/craigahobbs/chisel/commit/40f48cb) - update markdown-up tarball \(bug fixes\)

## 1.6.12 (2025-09-25)

- [b097dde](https://github.com/craigahobbs/chisel/commit/b097dde) - update markdown-up tarball \(bare-script end-of-line comments\)

## 1.6.11 (2025-09-25)

- [0dfc80d](https://github.com/craigahobbs/chisel/commit/0dfc80d) - update markdown-up tarball \(pager.bare keyboard commands\)

## 1.6.10 (2025-09-24)

- [7410cfc](https://github.com/craigahobbs/chisel/commit/7410cfc) - update markdown-up tarball \(element-model 1.2.3\)

## 1.6.9 (2025-09-24)

- [2103929](https://github.com/craigahobbs/chisel/commit/2103929) - update markdown-up tarball

## 1.6.8 (2025-09-23)

- [4b9b5c4](https://github.com/craigahobbs/chisel/commit/4b9b5c4) - update markdown-up tarball

## 1.6.7 (2025-09-17)

- [7167fa6](https://github.com/craigahobbs/chisel/commit/7167fa6) - update markdown-up tarball

## 1.6.6 (2025-09-17)

- [9503de1](https://github.com/craigahobbs/chisel/commit/9503de1) - update markdown-up tarball

## 1.6.5 (2025-09-16)

- [4d12f17](https://github.com/craigahobbs/chisel/commit/4d12f17) - update markdown-up tarball

## 1.6.4 (2025-08-25)

- [18417c6](https://github.com/craigahobbs/chisel/commit/18417c6) - update markdown-up tarball

## 1.6.3 (2025-08-22)

- [89e097e](https://github.com/craigahobbs/chisel/commit/89e097e) - update markdown-up tarball

## 1.6.2 (2025-07-31)

- [be1188f](https://github.com/craigahobbs/chisel/commit/be1188f) - improve chisel doc for wsgi_response actions

## 1.6.1 (2025-07-30)

- [4997169](https://github.com/craigahobbs/chisel/commit/4997169) - add _top hash param to chisel doc index links

## 1.6.0 (2025-07-25)

- [acfe761](https://github.com/craigahobbs/chisel/commit/acfe761) - don't validate wsgi_response action output

## 1.5.1 (2025-07-12)

- [da8f5ca](https://github.com/craigahobbs/chisel/commit/da8f5ca) - simplify doc static request creation

## 1.5.0 (2025-07-10)

- [487678c](https://github.com/craigahobbs/chisel/commit/487678c) - RedirectRequest and StaticRequest now work in non-chisel WSGI applications

## 1.4.10 (2025-06-11)

- [043728e](https://github.com/craigahobbs/chisel/commit/043728e) - update markdown-up tarball

## 1.4.9 (2025-06-01)

- [2e243c1](https://github.com/craigahobbs/chisel/commit/2e243c1) - update markdown-up tarball

## 1.4.8 (2025-05-09)

- [47598da](https://github.com/craigahobbs/chisel/commit/47598da) - add Python 3.14

## 1.4.7 (2025-04-30)

- [a056f35](https://github.com/craigahobbs/chisel/commit/a056f35) - update markdown-up tarball

## 1.4.6 (2025-03-31)

- [c5eeefa](https://github.com/craigahobbs/chisel/commit/c5eeefa) - eliminate use of .mds

## 1.4.5 (2025-03-31)

- [0f12296](https://github.com/craigahobbs/chisel/commit/0f12296) - update markdown-up tarball

- [4c85dc5](https://github.com/craigahobbs/chisel/commit/4c85dc5) - remove setup.cfg license classifier

## 1.4.4 (2025-03-23)

- [2d71582](https://github.com/craigahobbs/chisel/commit/2d71582) - update markdown-up tarball

## 1.4.3 (2025-03-22)

- [06468da](https://github.com/craigahobbs/chisel/commit/06468da) - update markdown-up tarball

## 1.4.2 (2025-03-21)

- [e5e9de9](https://github.com/craigahobbs/chisel/commit/e5e9de9) - fix create_doc_requests on windows

## 1.4.1 (2025-03-21)

- [1f30210](https://github.com/craigahobbs/chisel/commit/1f30210) - add create_doc_requests markdown_up argument

## 1.4.0 (2025-03-21)

- [587f7b8](https://github.com/craigahobbs/chisel/commit/587f7b8) - add MarkdownUp statics to create_doc_requests - enables offline docs

## 1.3.7 (2025-02-19)

- [8ab414f](https://github.com/craigahobbs/chisel/commit/8ab414f) - add create_doc_requests function markdown_up argument

## 1.3.6 (2024-10-02)

- [023b58c](https://github.com/craigahobbs/chisel/commit/023b58c) - add Python 3.13 \(really this time\)

## 1.3.5 (2024-10-02)

- [e842861](https://github.com/craigahobbs/chisel/commit/e842861) - add Python 3.13, remove Python 3.8 \(end-of-life\)

## 1.3.4 (2024-09-26)

- [2db4e5a](https://github.com/craigahobbs/chisel/commit/2db4e5a) - update markdown-up stub

- [d9cb8cb](https://github.com/craigahobbs/chisel/commit/d9cb8cb) - improved fix for distribution for Python 3.9

## 1.3.3 (2024-09-23)

- [bdfccf2](https://github.com/craigahobbs/chisel/commit/bdfccf2) - improved fix for distribution for Python 3.9

## 1.3.2 (2024-09-23)

- [9c75dce](https://github.com/craigahobbs/chisel/commit/9c75dce) - fix distribution for Python 3.9

## 1.3.1 (2024-09-23)

- [03f0e0e](https://github.com/craigahobbs/chisel/commit/03f0e0e) - fix Python 3.9, remove Python 3.8

## 1.3.0 (2024-09-23)

- [a78f126](https://github.com/craigahobbs/chisel/commit/a78f126) - embed chisel documentation front-end application

## 1.2.7 (2024-04-05)

- [0b620c0](https://github.com/craigahobbs/chisel/commit/0b620c0) - update chisel doc app stub

## 1.2.6 (2024-04-03)

- [220ce24](https://github.com/craigahobbs/chisel/commit/220ce24) - use markdown in setup.cfg

- [4033f9c](https://github.com/craigahobbs/chisel/commit/4033f9c) - convert docs to markdown

## 1.2.5 (2024-02-10)

- [e274b09](https://github.com/craigahobbs/chisel/commit/e274b09) - add Application.match_request method

## 1.2.4 (2023-11-14)

- [0a3cc68](https://github.com/craigahobbs/chisel/commit/0a3cc68) - doc app - add html preloads

## 1.2.3 (2023-06-28)

- [ea4e4ac](https://github.com/craigahobbs/chisel/commit/ea4e4ac) - add python 3.12 support, remove python 3.7 support \(end-of-life\)

## 1.2.2 (2022-10-31)

- [c700381](https://github.com/craigahobbs/chisel/commit/c700381) - eliminate use of deprecated cgi module

## 1.2.1 (2022-10-31)

- [eebd742](https://github.com/craigahobbs/chisel/commit/eebd742) - add setup.cfg long_description_content_type

- [9c29d74](https://github.com/craigahobbs/chisel/commit/9c29d74) - add pyproject.toml and setup.cfg, remove setup.py

## 1.2.0 (2022-08-23)

- [9c2b871](https://github.com/craigahobbs/chisel/commit/9c2b871) - remove Request.import_requests method

## 1.1.14 (2022-08-23)

- [be98214](https://github.com/craigahobbs/chisel/commit/be98214) - update readme

## 1.1.13 (2022-08-22)

- [4d5773f](https://github.com/craigahobbs/chisel/commit/4d5773f) - use sphinx alibaster theme for docs

- [613adf1](https://github.com/craigahobbs/chisel/commit/613adf1) - schema-markdown 1.2

## 1.1.12 (2022-08-18)

- [dd76316](https://github.com/craigahobbs/chisel/commit/dd76316) - simplify MarkdownUp app stub

## 1.1.11 (2022-07-28)

- [2528da3](https://github.com/craigahobbs/chisel/commit/2528da3) - use correct definition of ActionURL

## 1.1.10 (2022-05-23)

- [7bc2773](https://github.com/craigahobbs/chisel/commit/7bc2773) - add static doc/app.mds

## 1.1.9 (2022-05-13)

- [ce5ec9a](https://github.com/craigahobbs/chisel/commit/ce5ec9a) - cleanup doc app

## 1.1.8 (2022-05-12)

- [2322939](https://github.com/craigahobbs/chisel/commit/2322939) - port chisel documentation to markdown-script

## 1.1.7 (2022-05-10)

- [9ed9d44](https://github.com/craigahobbs/chisel/commit/9ed9d44) - schema-markdown 1.1.12

- [342606b](https://github.com/craigahobbs/chisel/commit/342606b) - add python 3.11 support

## 1.1.6 (2021-12-02)

- [cd312e4](https://github.com/craigahobbs/chisel/commit/cd312e4) - update chisel-doc stub

## 1.1.5 (2021-08-24)

- [7f6b93e](https://github.com/craigahobbs/chisel/commit/7f6b93e) - update readme

## 1.1.4 (2021-08-18)

- [79c82d2](https://github.com/craigahobbs/chisel/commit/79c82d2) - updates from python-package-template

## 1.1.3 (2021-08-17)

- [323a445](https://github.com/craigahobbs/chisel/commit/323a445) - updates from python-package-template

## 1.1.2 (2021-08-12)

- [a589512](https://github.com/craigahobbs/chisel/commit/a589512) - updates from python-package-template

## 1.1.1 (2021-07-26)

- [19265ff](https://github.com/craigahobbs/chisel/commit/19265ff) - simplify setup.py

## 1.1.0 (2021-07-22)

- [d7f8ff7](https://github.com/craigahobbs/chisel/commit/d7f8ff7) - rename \_\_version\_\_ to VERSION

## 1.0.7 (2021-07-21)

- [798b775](https://github.com/craigahobbs/chisel/commit/798b775) - update example doc link

## 1.0.6 (2021-07-20)

- [85a0475](https://github.com/craigahobbs/chisel/commit/85a0475) - fix readme doc link

## 1.0.5 (2021-07-18)

- [03dc963](https://github.com/craigahobbs/chisel/commit/03dc963) - fix inherited action error type

## 1.0.4 (2021-07-12)

- [de1f231](https://github.com/craigahobbs/chisel/commit/de1f231) - StaticRequest content is bytes

## 1.0.3 (2021-07-12)

- [65937ec](https://github.com/craigahobbs/chisel/commit/65937ec) - move doc static and redirect to docuementation doc group

## 1.0.2 (2021-07-07)

- [c09b6f6](https://github.com/craigahobbs/chisel/commit/c09b6f6) - update chisel-doc

## 1.0.1 (2021-06-18)

- [092dca4](https://github.com/craigahobbs/chisel/commit/092dca4) - chisel 1.0.1

## 1.0.0 (2021-06-18)

- [d6b4d09](https://github.com/craigahobbs/chisel/commit/d6b4d09) - chisel 1.0.0

## 0.9.129 (2021-06-18)

- [4d73381](https://github.com/craigahobbs/chisel/commit/4d73381) - use chisel-doc
