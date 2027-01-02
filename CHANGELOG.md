<!-- REMINDER: While updating changelog, also remember to update
the version in notification_service/__init.py__ -->

## [0.12.17](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.16...notification-service-api-v0.12.17) (2027-01-02)


### Dependencies

* Bump sqlparse from 0.6.0 to 0.6.1 ([b78ca56](https://github.com/City-of-Helsinki/notification-service-api/commit/b78ca56aa55951f166dc0a297254528d733507be))

## [0.12.16](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.15...notification-service-api-v0.12.16) (2026-12-15)


### Dependencies

* Bump django from 5.2.17 to 5.2.20 ([1807ce2](https://github.com/City-of-Helsinki/notification-service-api/commit/1807ce2437b51d449ecf50691b1b3ccdb76b0cb1))

## [0.12.15](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.14...notification-service-api-v0.12.15) (2026-11-23)


### Dependencies

* Bump dnspython from 2.9.0 to 2.9.2 ([646e7fb](https://github.com/City-of-Helsinki/notification-service-api/commit/646e7fb993e79cb4e3bfd7f6cb06f6435b255d56))

## [0.12.14](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.13...notification-service-api-v0.12.14) (2026-11-10)


### Dependencies

* Bump django-helusers from 1.3.0 to 1.3.2 ([b90bb19](https://github.com/City-of-Helsinki/notification-service-api/commit/b90bb1943188276a6c2371a8622d1b248ad9e0e5))
* Bump dnspython from 2.8.0 to 2.9.0 ([0adca94](https://github.com/City-of-Helsinki/notification-service-api/commit/0adca94561faa7314546c015c8db65929bbb7c46))
* Bump oauthlib from 4.0.0 to 4.0.1 ([95e1158](https://github.com/City-of-Helsinki/notification-service-api/commit/95e1158e4a243d82ee437ad2a7eed08d63cc96b7))
* Bump social-auth-core from 5.0.2 to 6.2.0 ([a228f56](https://github.com/City-of-Helsinki/notification-service-api/commit/a228f56b24ad48defe6232a17b2889b506d3c598))

## [0.12.13](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.12...notification-service-api-v0.12.13) (2026-10-26)


### Dependencies

* Bump certifi from 2026.6.17 to 2026.10.19 ([88d94c6](https://github.com/City-of-Helsinki/notification-service-api/commit/88d94c6051d01d76e810fc946bc6b5feec0dca70))
* Bump djangorestframework from 3.17.2 to 3.18.2 ([822f967](https://github.com/City-of-Helsinki/notification-service-api/commit/822f967fd39274cdd59708ce4fde0235105d0c03))
* Bump social-auth-core from 5.0.0 to 5.0.2 ([3a128a9](https://github.com/City-of-Helsinki/notification-service-api/commit/3a128a9f1cbf5c4eee5e243f49cd6fc7d0142a35))

## [0.12.12](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.11...notification-service-api-v0.12.12) (2026-10-13)


### Dependencies

* Bump django-helusers from 1.1.0 to 1.3.0 ([79f18d3](https://github.com/City-of-Helsinki/notification-service-api/commit/79f18d3ebc4352d620df3da19700044859195eaf))
* Bump oauthlib from 3.3.1 to 4.0.0 ([0485df8](https://github.com/City-of-Helsinki/notification-service-api/commit/0485df82494fe95a1d44fc1ce9029ac4612154b8))
* Bump pyjwt from 2.13.0 to 2.15.0 ([6966ef9](https://github.com/City-of-Helsinki/notification-service-api/commit/6966ef947aa410923e64e51cdaef87dd48d21270))
* Bump social-auth-core from 4.9.1 to 5.0.0 ([e84f9c5](https://github.com/City-of-Helsinki/notification-service-api/commit/e84f9c56156738ac3bd6273b5154b482ead298b6))
* Bump urllib3 from 2.7.0 to 2.8.0 ([ce39f38](https://github.com/City-of-Helsinki/notification-service-api/commit/ce39f382173475d454b3effffcbbac52bb0c1c86))

## [0.12.11](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.10...notification-service-api-v0.12.11) (2026-09-04)


### Dependencies

* Bump djangorestframework from 3.17.1 to 3.17.2 ([2c98c34](https://github.com/City-of-Helsinki/notification-service-api/commit/2c98c34c50d54a26eb846fc369ec7f7fa9d4b3e4))

## [0.12.10](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.9...notification-service-api-v0.12.10) (2026-08-25)


### Bug Fixes

* Mark methods that don't access instance data as static ([47a63ff](https://github.com/City-of-Helsinki/notification-service-api/commit/47a63ff7854adb5a6cd26421426ac80e3ba83a11))
* Reduce return points in create_object_states ([526d3c1](https://github.com/City-of-Helsinki/notification-service-api/commit/526d3c1d2f58206214c25c0f97e4352577fb02d2))
* Remove try/except in database health check test ([f20ea8a](https://github.com/City-of-Helsinki/notification-service-api/commit/f20ea8ac576aa04723bce18214b0044b8df4886d))
* Replace copy-only comprehension with list constructor ([1734f65](https://github.com/City-of-Helsinki/notification-service-api/commit/1734f65dd44def2375f45d859a13497e42d61f54))
* Replace map/lambda with list comprehension ([3c76392](https://github.com/City-of-Helsinki/notification-service-api/commit/3c7639225f3f768398f7469d98382505143f179c))
* Restrict readiness endpoint methods ([6aa9a2b](https://github.com/City-of-Helsinki/notification-service-api/commit/6aa9a2b9e789076c7598a242a14d806762bce35b))
* Use dict literal instead of dict() constructor ([a16081f](https://github.com/City-of-Helsinki/notification-service-api/commit/a16081f69cc79c5820014e6e64225bbca97094f2))
* Use logging.exception() for audit log commit failures ([0f1eb86](https://github.com/City-of-Helsinki/notification-service-api/commit/0f1eb8623cba0612baf70bb1fe9a083c30733877))
* Use union type expressions for type hints ([8e31af6](https://github.com/City-of-Helsinki/notification-service-api/commit/8e31af6fe65117f4b818bbc0268f816aa08cba16))


### Dependencies

* Bump sqlparse from 0.5.5 to 0.6.0 ([de1932d](https://github.com/City-of-Helsinki/notification-service-api/commit/de1932dbec880f8c36272c2ad39837835fb64646))

## [0.12.9](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.8...notification-service-api-v0.12.9) (2026-08-14)


### Dependencies

* Bump cryptography from 49.0.0 to 50.0.0 ([ccdc4ac](https://github.com/City-of-Helsinki/notification-service-api/commit/ccdc4ac0eac876fe4fd1a8ec6b35511f59a203cf))
* Bump django from 5.2.15 to 5.2.16 ([d059ea6](https://github.com/City-of-Helsinki/notification-service-api/commit/d059ea66405f41ebf7656bb335c4717ac2dd4a94))
* Bump django to latest 5.2.17 ([4a67574](https://github.com/City-of-Helsinki/notification-service-api/commit/4a67574c640fc41addfbd23598d9922e99a19f31))
* Bump pyasn1 from 0.6.3 to 0.6.4 ([a54d8a5](https://github.com/City-of-Helsinki/notification-service-api/commit/a54d8a5fa277e00f33236e1ea367353df580fd1b))

## [0.12.8](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.7...notification-service-api-v0.12.8) (2026-06-26)


### Bug Fixes

* Migrate custom_health_checks to django-health-check v4 API ([ceb200d](https://github.com/City-of-Helsinki/notification-service-api/commit/ceb200da1ce513c4364c615b3aab0a706e13cb7e))
* **release-please:** Update uv.lock TOML JSONPath ([2f071eb](https://github.com/City-of-Helsinki/notification-service-api/commit/2f071eb14a3f3d43adfbf5cd0aa4f3a401594993))
* Update resilient_logger API usage after library upgrade ([831d4f4](https://github.com/City-of-Helsinki/notification-service-api/commit/831d4f4f53e65ab3774648094f9ee7543f665242))


### Dependencies

* Move ipython and factory-boy to dev-dependencies ([3454ed5](https://github.com/City-of-Helsinki/notification-service-api/commit/3454ed5f167c6ecfcc376ac4fd23cfa34efd293b))
* Update pre-commit tool versions ([a6e4513](https://github.com/City-of-Helsinki/notification-service-api/commit/a6e4513c6c16d14d55f73bac157d00ac13afba4f))

## [0.12.7](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.6...notification-service-api-v0.12.7) (2026-06-23)


### Dependencies

* Bump cryptography from 46.0.7 to 48.0.1 ([23648f6](https://github.com/City-of-Helsinki/notification-service-api/commit/23648f6a25c493fe0eb4826ffb61b24dffc5f5a0))
* Bump pyjwt from 2.12.0 to 2.13.0 ([2ab3d18](https://github.com/City-of-Helsinki/notification-service-api/commit/2ab3d186c96032315c47302196fed4b7c73c619b))

## [0.12.6](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.5...notification-service-api-v0.12.6) (2026-05-20)


### Dependencies

* Bump idna from 3.11 to 3.15 ([53e8e05](https://github.com/City-of-Helsinki/notification-service-api/commit/53e8e05cd1b1d1ac63e987fc27928d6785669b40))

## [0.12.5](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.4...notification-service-api-v0.12.5) (2026-05-19)


### Dependencies

* Bump urllib3 from 2.6.3 to 2.7.0 ([8d0ecdb](https://github.com/City-of-Helsinki/notification-service-api/commit/8d0ecdbef6ad5a2e2f567bb487fabc208f463f92))

## [0.12.4](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.3...notification-service-api-v0.12.4) (2026-05-11)


### Dependencies

* Bump django from 5.2.13 to 5.2.14 ([e684a82](https://github.com/City-of-Helsinki/notification-service-api/commit/e684a8236080c26d387dfe8bf2b21868d15432df))
* Bump pip from 26.0 to 26.1 ([e1e737c](https://github.com/City-of-Helsinki/notification-service-api/commit/e1e737cc447103e09af78833e37745aaf9bd929d))

## [0.12.3](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.2...notification-service-api-v0.12.3) (2026-04-14)


### Dependencies

* Bump pytest from 9.0.2 to 9.0.3 ([da14a3d](https://github.com/City-of-Helsinki/notification-service-api/commit/da14a3da4e9b88bc53cfb8840b4999b79c973153))

## [0.12.2](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.1...notification-service-api-v0.12.2) (2026-04-09)


### Dependencies

* Bump cryptography from 46.0.6 to 46.0.7 ([41ed580](https://github.com/City-of-Helsinki/notification-service-api/commit/41ed58069eecdb803c90674cffddf9bc4da03013))
* Bump django from 5.2.12 to 5.2.13 ([9f4a0c9](https://github.com/City-of-Helsinki/notification-service-api/commit/9f4a0c9e5d86222d0bc969a0c3c2a7da722658c1))

## [0.12.1](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.12.0...notification-service-api-v0.12.1) (2026-04-02)


### Dependencies

* Bump cryptography from 46.0.5 to 46.0.6 ([0222f6f](https://github.com/City-of-Helsinki/notification-service-api/commit/0222f6fef99aadfb865686cf5e7b24e5e405b370))
* Bump ecdsa from 0.19.1 to 0.19.2 ([44e3188](https://github.com/City-of-Helsinki/notification-service-api/commit/44e31883af68dea1764ea324d0488d2fea89e90c))
* Bump pygments ([4620d39](https://github.com/City-of-Helsinki/notification-service-api/commit/4620d3992a1ef4a40779a220dbe750eb6f43d2a4))
* Bump requests from 2.32.5 to 2.33.0 ([a9baf2b](https://github.com/City-of-Helsinki/notification-service-api/commit/a9baf2b5ac1d38634b68e8a1072e69f608d324c1))

## [0.12.0](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.11.2...notification-service-api-v0.12.0) (2026-03-19)


### Features

* Disable django admin password login ([e35d6e2](https://github.com/City-of-Helsinki/notification-service-api/commit/e35d6e2b865bb2bfc21e984caee853a73223835d))

## [0.11.2](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.11.1...notification-service-api-v0.11.2) (2026-03-18)


### Dependencies

* Bump pyasn1 from 0.6.2 to 0.6.3 ([a40603b](https://github.com/City-of-Helsinki/notification-service-api/commit/a40603be872723f355123ac9ffd77771abde4649))

## [0.11.1](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.11.0...notification-service-api-v0.11.1) (2026-03-16)


### Dependencies

* Bump pyjwt from 2.10.1 to 2.12.0 ([9aef8b2](https://github.com/City-of-Helsinki/notification-service-api/commit/9aef8b26b0e1d7365e68aa7e2f0cae36446651c5))

## [0.11.0](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.10.5...notification-service-api-v0.11.0) (2026-03-05)


### Features

* Remove AuditLogEntry ([d69b6d5](https://github.com/City-of-Helsinki/notification-service-api/commit/d69b6d531826c299155732dc4e067d38d7f94a9a))


### Dependencies

* Bump django from 5.2.11 to 5.2.12 ([23ec336](https://github.com/City-of-Helsinki/notification-service-api/commit/23ec3365effcecea603188ee7c031d400fc6436a))

## [0.10.5](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.10.4...notification-service-api-v0.10.5) (2026-02-19)


### Dependencies

* Bump cryptography from 46.0.3 to 46.0.5 ([480df5c](https://github.com/City-of-Helsinki/notification-service-api/commit/480df5c7b24377af1076ca013700a5dd12963571))

## [0.10.4](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.10.3...notification-service-api-v0.10.4) (2026-02-18)


### Dependencies

* Bump sqlparse from 0.5.3 to 0.5.4 ([564ab91](https://github.com/City-of-Helsinki/notification-service-api/commit/564ab91ab5421d0a79d951bce594daa68a1f44ce))

## [0.10.3](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.10.2...notification-service-api-v0.10.3) (2026-02-18)


### Bug Fixes

* **audit_log:** Convert DeliveryLog messages report from dict to list ([24075a0](https://github.com/City-of-Helsinki/notification-service-api/commit/24075a0cacccb131b3a264d02dceafc7de4ec025))

## [0.10.2](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.10.1...notification-service-api-v0.10.2) (2026-02-04)


### Dependencies

* Bump django from 5.2.9 to 5.2.11 ([9bc3c11](https://github.com/City-of-Helsinki/notification-service-api/commit/9bc3c1193ec1e79194e19972c5388a19cbf60590))
* Bump pip from 25.3 to 26.0 ([f90de21](https://github.com/City-of-Helsinki/notification-service-api/commit/f90de21a04e7221d68ac279f840d0c7da4486b3d))

## [0.10.1](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.10.0...notification-service-api-v0.10.1) (2026-01-27)


### Dependencies

* Bump pyasn1 from 0.6.1 to 0.6.2 ([5e26359](https://github.com/City-of-Helsinki/notification-service-api/commit/5e2635944623489c4a273da5a1ce792e8983b53a))
* Bump wheel from 0.45.1 to 0.46.2 ([586d9fb](https://github.com/City-of-Helsinki/notification-service-api/commit/586d9fbbe19a0fabd825bb2654e1ceed1e6e0d90))

## [0.10.0](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.9.1...notification-service-api-v0.10.0) (2026-01-12)


### Features

* Remove logging audit logs to a logger ([10ea145](https://github.com/City-of-Helsinki/notification-service-api/commit/10ea14597836601b7a2babaa0c62579fccdc759a))
* Use a similar get_remote_address from other projects ([2827fed](https://github.com/City-of-Helsinki/notification-service-api/commit/2827fed95d4861a0fb0a80ac8e9bb31ff7ad8e5a))
* Use django-resilient-logger for audit logging ([3bfe35d](https://github.com/City-of-Helsinki/notification-service-api/commit/3bfe35de20e8939e4288758d27eed764d746bdd7))
* When audit logging is enabled logs will be put to DB ([e842ab6](https://github.com/City-of-Helsinki/notification-service-api/commit/e842ab6e2336d26a320fca559fd1a4a000438693))


### Dependencies

* Bump urllib3 ([5044b31](https://github.com/City-of-Helsinki/notification-service-api/commit/5044b311254c47eafd92b7d974fd16c54bf3379b))
* Bump urllib3 from 2.6.2 to 2.6.3 ([#124](https://github.com/City-of-Helsinki/notification-service-api/issues/124)) ([9b9d7bd](https://github.com/City-of-Helsinki/notification-service-api/commit/9b9d7bde4b6b9a5824b3dd32d88fc9be38969bc3))
* Move ipython to main requirements for better console ([44f5998](https://github.com/City-of-Helsinki/notification-service-api/commit/44f59980fad44fe8a831c26d864a2e908e5b9f7a))
* Move uwsgi to main requirements ([2c4af38](https://github.com/City-of-Helsinki/notification-service-api/commit/2c4af3814bd13589f48d447f361050d8fdcaa6dd))

## [0.9.1](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.9.0...notification-service-api-v0.9.1) (2025-12-04)


### Dependencies

* Bump django from 5.2.8 to 5.2.9 ([603307d](https://github.com/City-of-Helsinki/notification-service-api/commit/603307da26bc62d85c7a3fc9847d0bf92f80e38c))

## [0.9.0](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.8.0...notification-service-api-v0.9.0) (2025-12-01)


### Features

* Allow Sentry uWSGI-plugin to be optional ([51e9b72](https://github.com/City-of-Helsinki/notification-service-api/commit/51e9b729eec209ce5c53774aa388f9467da9685e))

## [0.8.0](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.7.0...notification-service-api-v0.8.0) (2025-11-26)


### Features

* Change log format to json ([f66447e](https://github.com/City-of-Helsinki/notification-service-api/commit/f66447eacc74504fd767007755a6cf9737abf509))

## [0.7.0](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.6.1...notification-service-api-v0.7.0) (2025-11-06)


### Features

* Allow dynamic sentry trace ignore paths ([4fd68bc](https://github.com/City-of-Helsinki/notification-service-api/commit/4fd68bccdb094acbbfd026cf380f2012124de24f))
* Enable sentry logging for uWSGI ([f4b5a07](https://github.com/City-of-Helsinki/notification-service-api/commit/f4b5a07f1a93d37a0af7c486a0137e0b3e8c2073))
* **sentry:** Update sentry configuration ([d93746b](https://github.com/City-of-Helsinki/notification-service-api/commit/d93746b8d66ee30df7d6231ea1d5bb7014b3ef3a))


### Dependencies

* Bump django from 5.2.7 to 5.2.8 ([8dc9f6e](https://github.com/City-of-Helsinki/notification-service-api/commit/8dc9f6e344fe104388385d94ab0a6ebedcaf18dd))
* Bump pip from 25.2 to 25.3 ([340d371](https://github.com/City-of-Helsinki/notification-service-api/commit/340d371aa803a199794d90da7f8aeba8c829a069))
* Bump sentry-sdk from 2.38.0 to 2.41.0 ([b912669](https://github.com/City-of-Helsinki/notification-service-api/commit/b912669ea4bcf5fc9e2effcf52af1464284daca4))

## [0.6.1](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.6.0...notification-service-api-v0.6.1) (2025-10-13)


### Dependencies

* Bump django from 5.2.6 to 5.2.7 ([2e1c1f3](https://github.com/City-of-Helsinki/notification-service-api/commit/2e1c1f37afdabef2dd4e8bd790c7b427a1d11296))
* Bump social-auth-app-django from 5.5.1 to 5.6.0 ([f069d5a](https://github.com/City-of-Helsinki/notification-service-api/commit/f069d5a4afae4b894d81d1ee3ef9374da9b62d36))

## [0.6.0](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.5.5...notification-service-api-v0.6.0) (2025-09-19)


### Features

* Migrate to django-csp 4.0 ([ac20b9f](https://github.com/City-of-Helsinki/notification-service-api/commit/ac20b9f123af785028b1f6bbc38f5cf5adf7c315))


### Bug Fixes

* **dependabot:** Update configuration ([5837a18](https://github.com/City-of-Helsinki/notification-service-api/commit/5837a18218dac5958a9e00323cf8d3978fa124f6))
* Remove deprecated sentry tracing flag ([b8d9658](https://github.com/City-of-Helsinki/notification-service-api/commit/b8d9658f1f3f2929117e4d84ce410f5e9bc24154))


### Dependencies

* Bump django 5.2 and requirements ([e0e2137](https://github.com/City-of-Helsinki/notification-service-api/commit/e0e213746cf3a122e3c67d9a8f8c5ef21ac66a4e))
* Generate hashes for requirements ([3e66283](https://github.com/City-of-Helsinki/notification-service-api/commit/3e66283ad9379014c924d760dca63ef5babd242e))
* Update ruff and pre-commit configurations ([44cb538](https://github.com/City-of-Helsinki/notification-service-api/commit/44cb538577764224f006b7d023761ecd20bd3bcd))
* Upgrade to python 3.12 ([d75bb44](https://github.com/City-of-Helsinki/notification-service-api/commit/d75bb446711c60ad64524b123d65f3dd67e968a4))
* Use psycopg-c instead of psycopg2 ([1a227d4](https://github.com/City-of-Helsinki/notification-service-api/commit/1a227d48e8cdd53038444dc3b4162f74b91c1b80))


### Documentation

* Update README and Docker docs ([e84245b](https://github.com/City-of-Helsinki/notification-service-api/commit/e84245bd6b7fed33002f80330d93a5e477e9858c))

## [0.5.5](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.5.4...notification-service-api-v0.5.5) (2025-09-10)


### Dependencies

* Bump django from 5.1.11 to 5.1.12 ([8f2bbe6](https://github.com/City-of-Helsinki/notification-service-api/commit/8f2bbe6ff339c9512ceff57808c6f6ec151b86d6))

## [0.5.4](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.5.3...notification-service-api-v0.5.4) (2025-08-13)


### Bug Fixes

* Add missing migration ([61662fc](https://github.com/City-of-Helsinki/notification-service-api/commit/61662fca51960fa5aaf735b815a3f9f50fe2de2f))
* Database password & refactor pipelines ([#99](https://github.com/City-of-Helsinki/notification-service-api/issues/99)) ([da029b8](https://github.com/City-of-Helsinki/notification-service-api/commit/da029b816a5469edeb191e3122bc37233f95b79f))


### Dependencies

* Bump urllib3 from 2.2.3 to 2.5.0 ([6cd6403](https://github.com/City-of-Helsinki/notification-service-api/commit/6cd64032ccd8b31fe4b116e5ee9ec7aa501e924b))

## [0.5.3](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.5.2...notification-service-api-v0.5.3) (2025-06-11)


### Dependencies

* Bump django from 5.1.10 to 5.1.11 ([981470b](https://github.com/City-of-Helsinki/notification-service-api/commit/981470bddf621914de46c55fdc16dfc123b9cee0))
* Bump requests from 2.32.3 to 2.32.4 ([462d835](https://github.com/City-of-Helsinki/notification-service-api/commit/462d835f78d9f388b1750abff0e66fed721a8608))

## [0.5.2](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.5.1...notification-service-api-v0.5.2) (2025-06-09)


### Dependencies

* Bump django from 5.1.9 to 5.1.10 ([0cd486a](https://github.com/City-of-Helsinki/notification-service-api/commit/0cd486aebaa1f671166e5c998178a9d0cb6b256f))

## [0.5.1](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.5.0...notification-service-api-v0.5.1) (2025-05-23)


### Dependencies

* Bump cryptography from 43.0.3 to 44.0.1 ([b6c510d](https://github.com/City-of-Helsinki/notification-service-api/commit/b6c510d41f4d1709c1c17612ac670fb619334983))
* Bump django from 5.1.2 to 5.1.9 ([25dff55](https://github.com/City-of-Helsinki/notification-service-api/commit/25dff55907509df7d8a519f6c3e9e76298ff6f3f))
* Bump python-jose from 3.3.0 to 3.4.0 ([3dc1b49](https://github.com/City-of-Helsinki/notification-service-api/commit/3dc1b497ba5d5b83212add3c3366d2f581370899))

## [0.5.0](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.4.1...notification-service-api-v0.5.0) (2024-12-02)


### Features

* Add prune_(delivery_log|django_admin_log) management commands ([76e1450](https://github.com/City-of-Helsinki/notification-service-api/commit/76e1450dce6d9d99f889ebcef3229a6a6d1ab20a))
* Add Table of Contents to all Markdown files except CHANGELOG.md ([c15e08c](https://github.com/City-of-Helsinki/notification-service-api/commit/c15e08c15eb2f02b5426ed29512beedf4464cd90))
* **auditlog:** Add "user_id" field to audit actor ([a4af758](https://github.com/City-of-Helsinki/notification-service-api/commit/a4af758bdb8a4c7954fbabe202753a3770ec041d))
* **auditlog:** Add a management command to prune the audit logs ([186b1bc](https://github.com/City-of-Helsinki/notification-service-api/commit/186b1bc1af152e6fb48b0553b698a2dcb9a4bda1))
* **auditlog:** Add audit log admin view mixin ([ccb9979](https://github.com/City-of-Helsinki/notification-service-api/commit/ccb9979d4826810fbe3ee75f447e78769b0c5d85))
* **auditlog:** Add AuditLogManager and AuditLogQuerySet ([51ee0a2](https://github.com/City-of-Helsinki/notification-service-api/commit/51ee0a2b10c34bb3e4cd420a0173a7763c508f77))
* **auditlog:** Add dry_run option to prune audit logs command ([1e39326](https://github.com/City-of-Helsinki/notification-service-api/commit/1e3932622f995d1ef2c4cb3f04f118673ad6e793))
* **auditlog:** Add is_sent option to prune audit logs command ([c3d2482](https://github.com/City-of-Helsinki/notification-service-api/commit/c3d2482d759ea809a5ba3f929c0b14d2e16707a8))
* **auditlog:** Add model_name in the audit log target ([33af4b9](https://github.com/City-of-Helsinki/notification-service-api/commit/33af4b947c7b76a2d6e22d2e449c88f1a69e1021))
* **auditlog:** Extend DeliveryLog admin view with audit logging ([f53ca5b](https://github.com/City-of-Helsinki/notification-service-api/commit/f53ca5b80fbdadb55e917552391134fc9664c140))
* **auditlog:** Install and init audit_log app ([f5e95c7](https://github.com/City-of-Helsinki/notification-service-api/commit/f5e95c7ca152f4926c71229a31e631787be4cdcc))
* **auditlog:** Message columns and filters to admin list view ([2c43e4f](https://github.com/City-of-Helsinki/notification-service-api/commit/2c43e4f69ac219b5bca6d798748bcc317da2787a))
* **auditlog:** Start writing the object states to audit log ([92384e4](https://github.com/City-of-Helsinki/notification-service-api/commit/92384e4993be1c575e04789200d9ea0960b6d2f9))
* **auditlog:** Store object states and diffs to audit event target ([ad8454c](https://github.com/City-of-Helsinki/notification-service-api/commit/ad8454ca49a13e6899c7358e8c702c6a663e023a))
* **auditlog:** Write audit log from delivery log api actions ([d5038a5](https://github.com/City-of-Helsinki/notification-service-api/commit/d5038a56e7f7e1ef3b1127a4b55c7ae7cc0d4e67))
* Delivery log admin search from report field ([8fd461e](https://github.com/City-of-Helsinki/notification-service-api/commit/8fd461e7bdb92aba95d5ac4ed06c611a9e060b59))
* Filter message logs with created at date ([3bf7e28](https://github.com/City-of-Helsinki/notification-service-api/commit/3bf7e2819519319d23f526706535d04c69505030))
* Improve user admin view ([a8e7d23](https://github.com/City-of-Helsinki/notification-service-api/commit/a8e7d23eafeb2fa613637339edb98ca441ae0bb3))
* Install and configure django-csp ([12875c4](https://github.com/City-of-Helsinki/notification-service-api/commit/12875c4bdce988011ca3885f70ff202cedc4ab7e))
* Message logs admin default ordering set to descending created at ([fd5a3d4](https://github.com/City-of-Helsinki/notification-service-api/commit/fd5a3d4420c776edeb43668cbdbfc03c201539c1))
* Message logs admin filter with status ([d9fe2c1](https://github.com/City-of-Helsinki/notification-service-api/commit/d9fe2c1a96ea04970ca9ea295ef4184974ba66ea))
* Prune audit/delivery/Django admin logs using uwsgi cron at night ([66cf503](https://github.com/City-of-Helsinki/notification-service-api/commit/66cf503e7365bce15ed9ff4c66d9b0d4c007d606))
* Search message logs with user email ([5687125](https://github.com/City-of-Helsinki/notification-service-api/commit/5687125f28f030d51c7bbbc63e9b7386539fe682))
* Validate input of send message and filter invalid phone numbers ([b8a8485](https://github.com/City-of-Helsinki/notification-service-api/commit/b8a8485675da5595cbb5ed5c0d2123c076ba760e))
* Whitelist only the auth service for CORS ([889e7a4](https://github.com/City-of-Helsinki/notification-service-api/commit/889e7a4fddda00b73bc0e49ff2f4cd8674f80f5d))


### Bug Fixes

* **auditlog:** Audit log model admin mixin save model operation value ([f45dda1](https://github.com/City-of-Helsinki/notification-service-api/commit/f45dda1ae61effa488bc159c2ed19aab37ce8862))
* **auditlog:** Write readlog only of current admin list page objects ([f140128](https://github.com/City-of-Helsinki/notification-service-api/commit/f140128ed8aa0960271d8cf581abfbb1f774b241))
* Hot reload when using docker compose by using .:/app volume mapping ([90d6f28](https://github.com/City-of-Helsinki/notification-service-api/commit/90d6f28908c347705b2d8aea3ab1e43a32d4e469))
* Remove cronjobs from uwsgi.ini, OpenShift is wanted for cronjobs ([5979301](https://github.com/City-of-Helsinki/notification-service-api/commit/5979301d92a06cf9d306b6577d48a8a36f294cb2))


### Documentation

* **auditlog:** Add a reference to structued log transfer ([a4ae0af](https://github.com/City-of-Helsinki/notification-service-api/commit/a4ae0af059a060a5f4ecd34ae577c58ac510b923))
* **auditlog:** Audit log object state storing ([ba07f41](https://github.com/City-of-Helsinki/notification-service-api/commit/ba07f41540999e2c007de4250dddb92f929e616a))
* **auditlog:** Init readme for audit log ([ea0a9ff](https://github.com/City-of-Helsinki/notification-service-api/commit/ea0a9ff077f9e7b2540588761c5d7f6c2c5c2355))

## [0.4.1](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.4.0...notification-service-api-v0.4.1) (2024-10-31)


### Bug Fixes

* Add DjangoIntegration to Sentry settings ([6438ca0](https://github.com/City-of-Helsinki/notification-service-api/commit/6438ca0605c045c23604aa9f586b005ef3b5b044))

## [0.4.0](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.3.3...notification-service-api-v0.4.0) (2024-10-30)


### Features

* Add build and release information to the readiness probe ([f76cfe3](https://github.com/City-of-Helsinki/notification-service-api/commit/f76cfe32a050472b36874448640911895721ed38))

## [0.3.3](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.3.2...notification-service-api-v0.3.3) (2024-10-30)


### Bug Fixes

* Add project in pyproject.toml to fix release please versioning ([471a296](https://github.com/City-of-Helsinki/notification-service-api/commit/471a2964a94f55b50a2e3b0191ff0bb63a2c9b71))
* **release:** Set release version to Django project ([3951bf2](https://github.com/City-of-Helsinki/notification-service-api/commit/3951bf2f2d95f3661dcf967888eec2bdeb727ed4))

## [0.3.2](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.3.1...notification-service-api-v0.3.2) (2024-10-30)


### Bug Fixes

* **release:** Set release version to Django project ([5463ad2](https://github.com/City-of-Helsinki/notification-service-api/commit/5463ad2a44992855d4e3f1bfc1562580bf88e0ae))


### Documentation

* Releasing with release-please process and deploying ([a336ccb](https://github.com/City-of-Helsinki/notification-service-api/commit/a336ccb5ecb2b7eeb849d102bd6aacdc326b2207))

## [0.3.1](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.3.0...notification-service-api-v0.3.1) (2024-10-29)


### Bug Fixes

* **release:** Trigger a new release with release-please ([3488748](https://github.com/City-of-Helsinki/notification-service-api/commit/3488748871ec9ec3f7ec7500b4f1d2b2483eb22a))

## [0.3.0](https://github.com/City-of-Helsinki/notification-service-api/compare/notification-service-api-v0.2.0...notification-service-api-v0.3.0) (2024-10-29)


### Features

* **deps:** Remove unused dependency to django-ilmoitin ([4a082a9](https://github.com/City-of-Helsinki/notification-service-api/commit/4a082a93f649eeee0c8e16be15ef58dfc18cac17))
* Healthz-endpoint checks the database connection ([0e88293](https://github.com/City-of-Helsinki/notification-service-api/commit/0e882939a88c182c4317b0e03b6557ac61a7a2ea))


### Bug Fixes

* Cache directory permission errors when running ruff & pytest ([cd3902d](https://github.com/City-of-Helsinki/notification-service-api/commit/cd3902d11eff6e40f10189f161ec5e55e0d9331b))
* Chained even more RUNs to make SonarCloud happy. ([a4d51ea](https://github.com/City-of-Helsinki/notification-service-api/commit/a4d51ea12fee5182d4afb5fad2278c712fac35d3))
* Compatibility with podman 5.2.3 ([3ed0300](https://github.com/City-of-Helsinki/notification-service-api/commit/3ed0300b7822428c2a379aa8ad7c99bf58f741ec))
* Manage.py can't be assumed to be executable. ([a12ea37](https://github.com/City-of-Helsinki/notification-service-api/commit/a12ea373ff9d96f771e3980926db762b53208c52))
* The 'version' attribute is deprecated ([e429802](https://github.com/City-of-Helsinki/notification-service-api/commit/e429802078926bc10d033b25fd0f818338c4a310))
* The entrypoint script calls manage.py, therefore it can't exist before /app. ([ded8a54](https://github.com/City-of-Helsinki/notification-service-api/commit/ded8a540db46c74ce701281c2d708ff5934d672f))


### Documentation

* Added description of what the project is about. ([910f8c0](https://github.com/City-of-Helsinki/notification-service-api/commit/910f8c0eb82b772f3ab4f95a06c22d9adca96a64))
* Bringing README up to date and adding details, as well as fixmes. ([6965dd6](https://github.com/City-of-Helsinki/notification-service-api/commit/6965dd6d5f21b98fc1b18e10f733f75a346e4bf3))
* Code formatting with ruff ([b322767](https://github.com/City-of-Helsinki/notification-service-api/commit/b322767cd486c1e2431cf63d2ce808b41a1e2b4c))
* Docker-compose is still by default a separate command ([81b63b6](https://github.com/City-of-Helsinki/notification-service-api/commit/81b63b6bc956b0516eb19d0d17947c724c819f30))
* Notes about docker-compose configuration and minor fixes. ([7e5fca5](https://github.com/City-of-Helsinki/notification-service-api/commit/7e5fca52067407b7b33e24bdd10874bef810bf95))
* Separated instructions without docker; possibly outdated. ([9930279](https://github.com/City-of-Helsinki/notification-service-api/commit/99302798b4d446551cd63d3787d6bc3d7020713d))

## [0.2.0] - 26 Mar 2024

### Added

- Keycloak integration

## [0.1.0] - 5 Oct 2020

### Added

- Notification REST API:
  - Add API token authentication
  - Add API to send SMS to phone numbers
  - Add delivery log endpoint to receive delivery report from webhook
  - Add API to query delivery report by message UUID

[Unreleased]: https://github.com/City-of-Helsinki/notificartion-service/compare/release-v0.1.0...HEAD
[0.1.0]: https://github.com/City-of-Helsinki/notification-service/releases/tag/release-v0.1.0
