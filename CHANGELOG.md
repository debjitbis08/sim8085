## [2.25.1](https://github.com/debjitbis08/sim8085/compare/v2.25.0...v2.25.1) (2026-11-29)


### Bug Fixes

* Let Plus users create share links ([f3d5aed](https://github.com/debjitbis08/sim8085/commit/f3d5aedeac61a49129957f48e0b7fbee765f3df5))

# [2.25.0](https://github.com/debjitbis08/sim8085/compare/v2.24.3...v2.25.0) (2026-10-11)


### Bug Fixes

* Track visitors without cookie consent in cookieless mode ([0d4b118](https://github.com/debjitbis08/sim8085/commit/0d4b1188d43e38630619c969e0887982f4aadb43))


### Features

* Add problem landing pages and measure practice use ([47d2853](https://github.com/debjitbis08/sim8085/commit/47d28533ca2c14bd9774be1021999fe59a5133be))
* Open all practice problems to every user ([0ad277c](https://github.com/debjitbis08/sim8085/commit/0ad277c36de1d47337fac0f5879fe523b34fda6b))

## [2.24.3](https://github.com/debjitbis08/sim8085/compare/v2.24.2...v2.24.3) (2026-10-10)


### Bug Fixes

* Grant Data API access to practice_progress explicitly ([c981f4a](https://github.com/debjitbis08/sim8085/commit/c981f4ad939fe1d34dfd3de67aa241c038bdb277))
* Send PostHog events through the b.sim8085.com reverse proxy ([21b2946](https://github.com/debjitbis08/sim8085/commit/21b2946f36ed4032d219ea0b305ef1f08a2c4779))

## [2.24.2](https://github.com/debjitbis08/sim8085/compare/v2.24.1...v2.24.2) (2026-08-26)


### Bug Fixes

* Keep the left icon rail inside a short window ([9e1fedd](https://github.com/debjitbis08/sim8085/commit/9e1fedd8770e7a7fe8f0798b34538ff202459d6c))
* Keep the rotating header button on one line ([1420c4c](https://github.com/debjitbis08/sim8085/commit/1420c4ccb1b6d35153476101194579e1a8fe770c))

## [2.24.1](https://github.com/debjitbis08/sim8085/compare/v2.24.0...v2.24.1) (2026-08-25)


### Bug Fixes

* Resolve the visitor country before deciding whether to load ads ([0421ff5](https://github.com/debjitbis08/sim8085/commit/0421ff5236a1a1cf61c66f0406d615f23448d4b3))

# [2.24.0](https://github.com/debjitbis08/sim8085/compare/v2.23.0...v2.24.0) (2026-08-23)


### Bug Fixes

* Refuse a macro defined inside a conditional block ([d0fa9b3](https://github.com/debjitbis08/sim8085/commit/d0fa9b3e49b83bf95a8a579b1e4a05d368741676))
* Resolve the label END names instead of handing back its name ([6c6627a](https://github.com/debjitbis08/sim8085/commit/6c6627a0a283c4d0efe36d6a3fb2efa682a4f1d6))


### Features

* An SDK-85 page, with the keypad and a modern interface onto it ([25c738f](https://github.com/debjitbis08/sim8085/commit/25c738ffb2f9df31334ca0ba5f09877b6a27448f))

# [2.23.0](https://github.com/debjitbis08/sim8085/compare/v2.22.0...v2.23.0) (2026-08-23)


### Bug Fixes

* A label's value is its address, and an address does not fit a byte ([dab518f](https://github.com/debjitbis08/sim8085/commit/dab518fede63210667972359d87555385a7591ae))
* Correct DAA's auxiliary carry and carry, found by CP/M exercisers ([eadd7ef](https://github.com/debjitbis08/sim8085/commit/eadd7effd46cf4e09fe592a5e3cf2c674fd3654b))
* Improve 8085 instruction accuracy and coverage ([21be716](https://github.com/debjitbis08/sim8085/commit/21be716c3a0b05b3d49be205d6d697bd8a9e8751))
* Improve missing operand spacing errors ([9918a74](https://github.com/debjitbis08/sim8085/commit/9918a74b665d9869018c76c409e1155db2043180))
* Keep the interrupt pins in the application store ([69ceed3](https://github.com/debjitbis08/sim8085/commit/69ceed39a1fe60919cd719b299ddf49502daa97a))
* Register each device once, and refuse to map one that cannot be clocked ([4eb2b64](https://github.com/debjitbis08/sim8085/commit/4eb2b647b73dc1917f2f365310a0c8ec5022a034))
* Separate the interrupt pins from the processor's view in serialized state ([dd4e5b6](https://github.com/debjitbis08/sim8085/commit/dd4e5b6c07fd89e3a00433e59d377b8f304b01d1))
* Stop devices owning the interrupt pins, and make the machine explicit ([6f0c282](https://github.com/debjitbis08/sim8085/commit/6f0c282dfd2bd2424c7278d8683b11bcecf90809))


### Features

* Add conditional assembly, macros and DS, so the SDK-85 monitor assembles ([c99e1c7](https://github.com/debjitbis08/sim8085/commit/c99e1c74dbff0ff52a503ec5131ba96f20e22c95))
* Add DW and the missing expression operators to the assembler ([8443765](https://github.com/debjitbis08/sim8085/commit/844376524879108d31972358e62f76a136347113))
* Build the SDK-85 machine so the 8279 answers on the bus ([5eb767c](https://github.com/debjitbis08/sim8085/commit/5eb767c988fdc8be5e8e2fba6b1a907532ae92a4))
* Expose the SDK-85 machine to JavaScript, and drive EXAM REG properly ([4523fc9](https://github.com/debjitbis08/sim8085/commit/4523fc9a883a0ba189047cb106ec3b44d8e1d4b8))
* Let devices drive the interrupt lines and answer on the port space ([c6c04dc](https://github.com/debjitbis08/sim8085/commit/c6c04dc4ca93681e91890465091e04cba1f5461d))
* Model the 8155 timer, completing GO and SINGLE STEP ([65eb426](https://github.com/debjitbis08/sim8085/commit/65eb4262b0604ec5c4a46c9447784968ab069faa))

# [2.22.0](https://github.com/debjitbis08/sim8085/compare/v2.21.0...v2.22.0) (2026-08-21)


### Bug Fixes

* Correct DSUB flags against the original 1979 publication ([cee70fa](https://github.com/debjitbis08/sim8085/commit/cee70fad659c1ca0d7a6cc6e587a8f98c9af2c5f))
* Correct three assembler defects found by the Intel manual examples ([26698ff](https://github.com/debjitbis08/sim8085/commit/26698ff5880ca7645a9bb29159a9da454ca057c2))
* Write V and K from ADI, CPI and DAA, and correct CPI's AC flag ([b5f6ab2](https://github.com/debjitbis08/sim8085/commit/b5f6ab28518fdf6508bc5fe248711e09a1f44ea0))


### Features

* Add deterministic step-by-step practice exercises ([ca8c6eb](https://github.com/debjitbis08/sim8085/commit/ca8c6eb76d7ee79c7288dd6184ac467fb190415f))
* Add the eight remaining priority practice problems ([8119df8](https://github.com/debjitbis08/sim8085/commit/8119df8e99e670e6a04b1651e0c9f2056177ced6))
* Say where a completed step was saved ([117dcce](https://github.com/debjitbis08/sim8085/commit/117dcce79651fc96cadff8c4106b5b001be39ffb))
* Support the ten undocumented 8085 instructions ([a69c38e](https://github.com/debjitbis08/sim8085/commit/a69c38ed176c1007ecd81bec3c12a7b4dce70ea0)), closes [#16](https://github.com/debjitbis08/sim8085/issues/16)

# [2.21.0](https://github.com/debjitbis08/sim8085/compare/v2.20.5...v2.21.0) (2026-07-31)


### Bug Fixes

* Honor cookie consent and cut PostHog autocapture volume ([1d77d18](https://github.com/debjitbis08/sim8085/commit/1d77d18430d4f7408f3245157acc5f38ca85ad0b))
* Send custom events to the initialized PostHog instance ([97465b4](https://github.com/debjitbis08/sim8085/commit/97465b4beb055a5faf25b6ba891f1fc774cb33d0))
* Surface AI failures, upgrade models and cut OpenAI cost ([dc936e3](https://github.com/debjitbis08/sim8085/commit/dc936e3e104c9365f712d68fa437339fbcf74772))


### Features

* Render AI responses as sanitized markdown ([ff2a12b](https://github.com/debjitbis08/sim8085/commit/ff2a12b79e44b928e6fcdb20a0a3cdbf0f5fe12a))

## [2.20.5](https://github.com/debjitbis08/sim8085/compare/v2.20.4...v2.20.5) (2026-02-23)


### Bug Fixes

* Update ads to use generic component ([54afcfe](https://github.com/debjitbis08/sim8085/commit/54afcfe8dbdcc5efa9f144347aadd8b6d751a5af))

## [2.20.4](https://github.com/debjitbis08/sim8085/compare/v2.20.3...v2.20.4) (2026-02-04)


### Bug Fixes

* Fix title for search engines ([be45452](https://github.com/debjitbis08/sim8085/commit/be4545237c835b25a07a7d9a8c3975e75f1bd6d2))

## [2.20.3](https://github.com/debjitbis08/sim8085/compare/v2.20.2...v2.20.3) (2026-02-04)


### Bug Fixes

* Show better instructions for Tutor tab ([83e9fc2](https://github.com/debjitbis08/sim8085/commit/83e9fc290d3b0823b333becd031d8444026e92fc))

## [2.20.2](https://github.com/debjitbis08/sim8085/compare/v2.20.1...v2.20.2) (2026-01-30)


### Bug Fixes

* Update AI models ([45c9402](https://github.com/debjitbis08/sim8085/commit/45c94025525094b20e7a97c8e2f7bf2976bb344b))

## [2.20.1](https://github.com/debjitbis08/sim8085/compare/v2.20.0...v2.20.1) (2026-01-27)


### Bug Fixes

* Add simple way to copy binary value ([5b1a912](https://github.com/debjitbis08/sim8085/commit/5b1a91250159c96d52c179b49907a275a0eb4607))

# [2.20.0](https://github.com/debjitbis08/sim8085/compare/v2.19.1...v2.20.0) (2026-01-25)


### Features

* Introduce metric data ([62ea991](https://github.com/debjitbis08/sim8085/commit/62ea991db24e6254e9d4e6aca49502935dffbb5b))

## [2.19.1](https://github.com/debjitbis08/sim8085/compare/v2.19.0...v2.19.1) (2026-01-24)


### Bug Fixes

* Fix plus status page ([233fa77](https://github.com/debjitbis08/sim8085/commit/233fa77ee51966ffe677590b749fae3bdb75801d))

# [2.19.0](https://github.com/debjitbis08/sim8085/compare/v2.18.23...v2.19.0) (2025-12-14)


### Features

* Add download for compiles binary file ([10bce3d](https://github.com/debjitbis08/sim8085/commit/10bce3d31d3f0f350c5b4818f7aec0c800fd601b))

## [2.18.23](https://github.com/debjitbis08/sim8085/compare/v2.18.22...v2.18.23) (2025-07-06)


### Bug Fixes

* Improve assembler error for missing colon ([7c1a81d](https://github.com/debjitbis08/sim8085/commit/7c1a81d4db8410c2137d0631a5912cf3b44b8db4))

## [2.18.22](https://github.com/debjitbis08/sim8085/compare/v2.18.21...v2.18.22) (2025-07-05)


### Bug Fixes

* Add donation link in Plus Dialog ([c558b40](https://github.com/debjitbis08/sim8085/commit/c558b40df4feb84e289059ee8973da9974b185c0))

## [2.18.21](https://github.com/debjitbis08/sim8085/compare/v2.18.20...v2.18.21) (2025-07-04)


### Bug Fixes

* Highlight pricing better ([ce28da6](https://github.com/debjitbis08/sim8085/commit/ce28da69aa6b00bb91c47803d070022c34c59fb7))


### Performance Improvements

* Add caching for tier data ([edfd9d7](https://github.com/debjitbis08/sim8085/commit/edfd9d7a848772e4ab12b335d01623ae95eb4a09))

## [2.18.20](https://github.com/debjitbis08/sim8085/compare/v2.18.19...v2.18.20) (2025-07-04)


### Bug Fixes

* Fix payment webhook ([0492eb5](https://github.com/debjitbis08/sim8085/commit/0492eb59b742d13cc35114b088e3deb65b1a4113))

## [2.18.19](https://github.com/debjitbis08/sim8085/compare/v2.18.18...v2.18.19) (2025-07-04)


### Bug Fixes

* Fix workspace creation on initial file save ([b651927](https://github.com/debjitbis08/sim8085/commit/b6519271d9c3e5d8b8eecff7f0dcb5a65f0c677f))

## [2.18.18](https://github.com/debjitbis08/sim8085/compare/v2.18.17...v2.18.18) (2025-07-04)


### Bug Fixes

* Fix loading files with NULL Home folder ([5ff84bf](https://github.com/debjitbis08/sim8085/commit/5ff84bfe26f4d13e0b871b4de7c21f1f32b64eda))
* Fix no workspace condition in initial file save ([a65376f](https://github.com/debjitbis08/sim8085/commit/a65376f0702e4bb2fde60beef732f24b72771ca9))

## [2.18.17](https://github.com/debjitbis08/sim8085/compare/v2.18.16...v2.18.17) (2025-07-03)


### Bug Fixes

* Fix reading workspace ([ebed69b](https://github.com/debjitbis08/sim8085/commit/ebed69b8ae3b7720329ea956d39a141c2f964258))

## [2.18.16](https://github.com/debjitbis08/sim8085/compare/v2.18.15...v2.18.16) (2025-07-03)


### Bug Fixes

* Fix file save ([14509d2](https://github.com/debjitbis08/sim8085/commit/14509d2f83d76d14d389f06b3133da8be2dde59d))

## [2.18.15](https://github.com/debjitbis08/sim8085/compare/v2.18.14...v2.18.15) (2025-07-03)


### Bug Fixes

* Fix ad container width ([e55bcff](https://github.com/debjitbis08/sim8085/commit/e55bcff180bf9360053568efcec22adff33fb18e))

## [2.18.14](https://github.com/debjitbis08/sim8085/compare/v2.18.13...v2.18.14) (2025-07-03)


### Bug Fixes

* Allow full width ad slot ([12ba60a](https://github.com/debjitbis08/sim8085/commit/12ba60ad0ae35c0032c826a94d3c36617c450cf0))
* Show file name in title ([24879a3](https://github.com/debjitbis08/sim8085/commit/24879a3507acdc7a61d9401edf8e9522520d0bc4))

## [2.18.13](https://github.com/debjitbis08/sim8085/compare/v2.18.12...v2.18.13) (2025-07-03)


### Bug Fixes

* Fix ad slot dimensions ([127b0ba](https://github.com/debjitbis08/sim8085/commit/127b0ba311e846bd6e4a2694ce5fdd19132796a3))

## [2.18.12](https://github.com/debjitbis08/sim8085/compare/v2.18.11...v2.18.12) (2025-07-02)


### Bug Fixes

* Make product id public ([4b5b1f3](https://github.com/debjitbis08/sim8085/commit/4b5b1f3fd1b499f904a6030eb8f42901146bdcd8))

## [2.18.11](https://github.com/debjitbis08/sim8085/compare/v2.18.10...v2.18.11) (2025-07-02)


### Bug Fixes

* Add sample programs link in header ([bc271d7](https://github.com/debjitbis08/sim8085/commit/bc271d7448efe5a4f32eafa36a077440ab2d76f4))

## [2.18.10](https://github.com/debjitbis08/sim8085/compare/v2.18.9...v2.18.10) (2025-07-02)


### Bug Fixes

* Fix header link ([6cff7a1](https://github.com/debjitbis08/sim8085/commit/6cff7a180fb66f2ccc93e1569f04a30a62719de3))

## [2.18.9](https://github.com/debjitbis08/sim8085/compare/v2.18.8...v2.18.9) (2025-07-02)


### Bug Fixes

* Improve dialog layout on mobile ([9cf09d9](https://github.com/debjitbis08/sim8085/commit/9cf09d93dbeb8ad6a16652c12ca576c818893fed))
* Scroll to line when debugging ([3820436](https://github.com/debjitbis08/sim8085/commit/38204360bfbde35c24220edeb36438ee6cd244f8)), closes [#75](https://github.com/debjitbis08/sim8085/issues/75)
* Switch to dodo payments ([f81d2e9](https://github.com/debjitbis08/sim8085/commit/f81d2e90931f3fefea841a7f733fe1c4e192bc2c))

## [2.18.8](https://github.com/debjitbis08/sim8085/compare/v2.18.7...v2.18.8) (2025-07-02)


### Bug Fixes

* Rotate ad on tab visibility ([d606ebe](https://github.com/debjitbis08/sim8085/commit/d606ebeb654dbd72151f7b1a7a35c42add2572aa))
* Show login dialog on save ([6e16c3e](https://github.com/debjitbis08/sim8085/commit/6e16c3e769e073fc5c742d3b5e4009f651c81655))

## [2.18.7](https://github.com/debjitbis08/sim8085/compare/v2.18.6...v2.18.7) (2025-07-02)


### Bug Fixes

* Fix right panel alignment ([a4a8284](https://github.com/debjitbis08/sim8085/commit/a4a828472cf32e7a5afbb296a43e665dd306fc4a))

## [2.18.6](https://github.com/debjitbis08/sim8085/compare/v2.18.5...v2.18.6) (2025-07-02)


### Bug Fixes

* Fix layout breakage ([de87660](https://github.com/debjitbis08/sim8085/commit/de8766047271c20450a885ffa6216b3222015ce9))

## [2.18.5](https://github.com/debjitbis08/sim8085/compare/v2.18.4...v2.18.5) (2025-07-02)


### Bug Fixes

* Adjust slot for viewability ([a849161](https://github.com/debjitbis08/sim8085/commit/a84916123045977811d7c4054f14cd31e26cee7b))

## [2.18.4](https://github.com/debjitbis08/sim8085/compare/v2.18.3...v2.18.4) (2025-07-02)


### Bug Fixes

* Center the ad slot ([b4a6ee7](https://github.com/debjitbis08/sim8085/commit/b4a6ee7aab2655e138a70f94908700a06e82b3dc))

## [2.18.3](https://github.com/debjitbis08/sim8085/compare/v2.18.2...v2.18.3) (2025-07-02)


### Bug Fixes

* Change donation link to use dodo ([7f31857](https://github.com/debjitbis08/sim8085/commit/7f318579ff269d87d92d3e8963c5ef82ebd51510))

## [2.18.2](https://github.com/debjitbis08/sim8085/compare/v2.18.1...v2.18.2) (2025-07-02)


### Bug Fixes

* Add authorization to APIs ([65c3497](https://github.com/debjitbis08/sim8085/commit/65c3497ef3d68d14c1ec1555073f30f5c1fe817e))
* Add dodo webhook ([a5262ec](https://github.com/debjitbis08/sim8085/commit/a5262ecf29d6010434a0768754205794c5f0e943))
* Fix dodo webhook secrets ([34379e6](https://github.com/debjitbis08/sim8085/commit/34379e6a62a144a2bf1d2d130e8ec8adcc0167be))
* Proper message on share without save ([da6bf53](https://github.com/debjitbis08/sim8085/commit/da6bf536638f3b5d7f71d72eb6f921b785ff8834))
* Proper responsiveness for ads ([258393b](https://github.com/debjitbis08/sim8085/commit/258393bdf79c9262e692d8b3b28d9226aa7eab74))

## [2.18.1](https://github.com/debjitbis08/sim8085/compare/v2.18.0...v2.18.1) (2025-06-29)


### Bug Fixes

* Fix code formatting for EQU directive ([1362ab0](https://github.com/debjitbis08/sim8085/commit/1362ab0492378afbccbe759dcfc68e5edc6c4035))

# [2.18.0](https://github.com/debjitbis08/sim8085/compare/v2.17.21...v2.18.0) (2025-06-28)


### Bug Fixes

* Fix code formatter JS bug ([870678f](https://github.com/debjitbis08/sim8085/commit/870678fbe9db935e1db4c1ec2941d411222c226d))
* Update workspace login message ([5b53602](https://github.com/debjitbis08/sim8085/commit/5b536024ee266fa640da53c2c18daa910bf68bde))


### Features

* Add Tutor ([e7f4c40](https://github.com/debjitbis08/sim8085/commit/e7f4c40f6460834c4805e380f8a6515197222e77))

## [2.17.21](https://github.com/debjitbis08/sim8085/compare/v2.17.20...v2.17.21) (2025-06-28)


### Bug Fixes

* Fix code formatter ([4a10417](https://github.com/debjitbis08/sim8085/commit/4a10417017e343c4c214fd719aedf4fa334bdc60))
* Fix reading env vars ([f563cd4](https://github.com/debjitbis08/sim8085/commit/f563cd44fc48b6d1b4c7ce6a8e94b22495424b54))
* Wait for new element before rotation ([1e3ebc0](https://github.com/debjitbis08/sim8085/commit/1e3ebc0df4553af7c96748b13a11469b4bcb43a6))

## [2.17.20](https://github.com/debjitbis08/sim8085/compare/v2.17.19...v2.17.20) (2025-06-27)


### Bug Fixes

* Fix the tutorial pages ([fbd8a3a](https://github.com/debjitbis08/sim8085/commit/fbd8a3a660030ea088216c1f5a2c1b46ebed75d7))

## [2.17.19](https://github.com/debjitbis08/sim8085/compare/v2.17.18...v2.17.19) (2025-06-27)


### Bug Fixes

* Fix JS errors in pushing ad ([02736f6](https://github.com/debjitbis08/sim8085/commit/02736f6744212c679c1d2b35a63b0992042b0ed5))

## [2.17.18](https://github.com/debjitbis08/sim8085/compare/v2.17.17...v2.17.18) (2025-06-27)


### Bug Fixes

* Add ad rotation ([926569a](https://github.com/debjitbis08/sim8085/commit/926569a3fb95e62da6c280eb39a9bc1b5ceaa204))

## [2.17.17](https://github.com/debjitbis08/sim8085/compare/v2.17.16...v2.17.17) (2025-06-26)


### Bug Fixes

* Wait for ref el in ad ([77195b3](https://github.com/debjitbis08/sim8085/commit/77195b3dd1acd50a8ea8629dc86ed80d6441ae1c))

## [2.17.16](https://github.com/debjitbis08/sim8085/compare/v2.17.15...v2.17.16) (2025-06-26)


### Bug Fixes

* Debug ref during ad load ([2721c2d](https://github.com/debjitbis08/sim8085/commit/2721c2db029ec710ea9f261ef9b508c018182205))

## [2.17.15](https://github.com/debjitbis08/sim8085/compare/v2.17.14...v2.17.15) (2025-06-26)


### Bug Fixes

* Remove test attr ([255acaa](https://github.com/debjitbis08/sim8085/commit/255acaa77556e1fd84b01f15920796db66510cc5))

## [2.17.14](https://github.com/debjitbis08/sim8085/compare/v2.17.13...v2.17.14) (2025-06-26)


### Bug Fixes

* Wait for element in ad sense logic ([3689471](https://github.com/debjitbis08/sim8085/commit/3689471a194f4e432bc0702aacc60512e915530b))

## [2.17.13](https://github.com/debjitbis08/sim8085/compare/v2.17.12...v2.17.13) (2025-06-26)


### Bug Fixes

* Debug initial ad rendering ([a26f349](https://github.com/debjitbis08/sim8085/commit/a26f34928a47e4190138d2152c18b1f259c1e4ca))

## [2.17.12](https://github.com/debjitbis08/sim8085/compare/v2.17.11...v2.17.12) (2025-06-26)


### Bug Fixes

* Fix ad sense push on load ([69f6761](https://github.com/debjitbis08/sim8085/commit/69f67615c1d468525d8d8061a843afe2f17ba9b7))

## [2.17.11](https://github.com/debjitbis08/sim8085/compare/v2.17.10...v2.17.11) (2025-06-26)


### Bug Fixes

* Add better ad container visibility logic ([b3fb9d6](https://github.com/debjitbis08/sim8085/commit/b3fb9d6f99a080092f83276fd4c02e6214ba06af))

## [2.17.10](https://github.com/debjitbis08/sim8085/compare/v2.17.9...v2.17.10) (2025-06-26)


### Bug Fixes

* Fix AdContainer visibility ([637f3fc](https://github.com/debjitbis08/sim8085/commit/637f3fc3f7e0ea3d200c9b1fa07b194d87edd9a0))

## [2.17.9](https://github.com/debjitbis08/sim8085/compare/v2.17.8...v2.17.9) (2025-06-26)


### Bug Fixes

* Fix ad container visibility ([3ba69c8](https://github.com/debjitbis08/sim8085/commit/3ba69c837b501b90fc8511c73ceba76398f21935))

## [2.17.8](https://github.com/debjitbis08/sim8085/compare/v2.17.7...v2.17.8) (2025-06-26)


### Bug Fixes

* Fix display of ad slot ([8218105](https://github.com/debjitbis08/sim8085/commit/82181058300f3fce22efb624193ac8792209735f))

## [2.17.7](https://github.com/debjitbis08/sim8085/compare/v2.17.6...v2.17.7) (2025-06-26)


### Bug Fixes

* Enable explain with AI feature ([916d80a](https://github.com/debjitbis08/sim8085/commit/916d80abb45eeeb8f8fb4aae44a04b630da40447))

## [2.17.6](https://github.com/debjitbis08/sim8085/compare/v2.17.5...v2.17.6) (2025-06-26)


### Bug Fixes

* Fix cookie banner ([bac9982](https://github.com/debjitbis08/sim8085/commit/bac998237497eca2424657e3a15bfb7bb08178c9))

## [2.17.5](https://github.com/debjitbis08/sim8085/compare/v2.17.4...v2.17.5) (2025-06-26)


### Bug Fixes

* Improve workspace message ([4dd162c](https://github.com/debjitbis08/sim8085/commit/4dd162c9e42cdc844f4a5ff00fb5bd8e6bd7e2b8))

## [2.17.4](https://github.com/debjitbis08/sim8085/compare/v2.17.3...v2.17.4) (2025-06-26)


### Bug Fixes

* Enable workspace feature ([59773bd](https://github.com/debjitbis08/sim8085/commit/59773bd3dd00ec10a097177075157ed57ab80a0e))

## [2.17.3](https://github.com/debjitbis08/sim8085/compare/v2.17.2...v2.17.3) (2025-06-26)


### Bug Fixes

* Restrict right panel collapse for free tier ([3c7f67f](https://github.com/debjitbis08/sim8085/commit/3c7f67fb0b10361fb97a37b203e743e852d0ab40))

## [2.17.2](https://github.com/debjitbis08/sim8085/compare/v2.17.1...v2.17.2) (2025-06-26)


### Bug Fixes

* Do not ads for PLUS users ([fd64cc6](https://github.com/debjitbis08/sim8085/commit/fd64cc678ea868bace94f8d8bc9690fbfb55a506))

## [2.17.1](https://github.com/debjitbis08/sim8085/compare/v2.17.0...v2.17.1) (2025-06-26)


### Bug Fixes

* Fix consent for ads ([d2ed49d](https://github.com/debjitbis08/sim8085/commit/d2ed49dc26cdae1f7599ba3f7f29daee73694d92))

# [2.17.0](https://github.com/debjitbis08/sim8085/compare/v2.16.15...v2.17.0) (2025-06-26)


### Bug Fixes

* Add subscription status link in profile menu ([3f9bd91](https://github.com/debjitbis08/sim8085/commit/3f9bd914f6647a8ca92d3454f342f97d96962ec5))
* Add unsaved file dialog ([786bfe6](https://github.com/debjitbis08/sim8085/commit/786bfe6169e53ca122eac3dbb67f090c91809ce0))
* Avoid rendering ad when right panel is hidden ([6d3ebe0](https://github.com/debjitbis08/sim8085/commit/6d3ebe026de16e39504b30e30b9b4626a6403394))
* Better icons for file actions ([4226949](https://github.com/debjitbis08/sim8085/commit/422694957a5c37570410b1b94fada73c884c9016))
* Improve plus pages ([d50d3d1](https://github.com/debjitbis08/sim8085/commit/d50d3d1c63dacf0f08b8197b397d432e358ce4ab))
* Improve upgrade and thank you page ([4bbd427](https://github.com/debjitbis08/sim8085/commit/4bbd4273964e53470a20b3794411151c104d2a4b))
* Improve upgrade pages styles ([155a412](https://github.com/debjitbis08/sim8085/commit/155a412465a2cb06b731b1439cfd16a324a0932d))
* Support creating temporary files ([a6f6db8](https://github.com/debjitbis08/sim8085/commit/a6f6db8324b0aef1cc56aa67be89a75cab08bd7d))


### Features

* Add file sharing ([387ba3a](https://github.com/debjitbis08/sim8085/commit/387ba3a94ea9b39b29f8f2bec90b54f759c38160))

## [2.16.15](https://github.com/debjitbis08/sim8085/compare/v2.16.14...v2.16.15) (2025-06-24)


### Bug Fixes

* Fix razorpay webhook ([c4e79ce](https://github.com/debjitbis08/sim8085/commit/c4e79ce45e9f36309c0b5f26779c22cdbeea1832))

## [2.16.14](https://github.com/debjitbis08/sim8085/compare/v2.16.13...v2.16.14) (2025-06-24)


### Bug Fixes

* Try removing all redirects ([dec6972](https://github.com/debjitbis08/sim8085/commit/dec697272b6c26dc39d5dcf873006a0cf1127a59))

## [2.16.13](https://github.com/debjitbis08/sim8085/compare/v2.16.12...v2.16.13) (2025-06-24)


### Bug Fixes

* Fix redirect for APIs ([de8c421](https://github.com/debjitbis08/sim8085/commit/de8c421146da71adc4a4dd380fd227d1801352fd))

## [2.16.12](https://github.com/debjitbis08/sim8085/compare/v2.16.11...v2.16.12) (2025-06-24)


### Bug Fixes

* Do not pay button for Plus users ([cf98cbd](https://github.com/debjitbis08/sim8085/commit/cf98cbd5c6cdfeeaa1bcac894d4a8a40bf8897d2))
* Fix netlify redirects ([234dd5b](https://github.com/debjitbis08/sim8085/commit/234dd5b1201ac010f8dc741c631c23d086ccb98f))

## [2.16.11](https://github.com/debjitbis08/sim8085/compare/v2.16.10...v2.16.11) (2025-06-24)


### Bug Fixes

* Fix adsense layout ([2cebf22](https://github.com/debjitbis08/sim8085/commit/2cebf226885705123a75333e0359c71b8852fe39))

## [2.16.10](https://github.com/debjitbis08/sim8085/compare/v2.16.9...v2.16.10) (2025-06-24)


### Bug Fixes

* Fix ad dimensions ([aad797a](https://github.com/debjitbis08/sim8085/commit/aad797ad42feff81570a58aec9e20109ff4a556b))

## [2.16.9](https://github.com/debjitbis08/sim8085/compare/v2.16.8...v2.16.9) (2025-06-24)


### Bug Fixes

* Fix ad container width ([636861b](https://github.com/debjitbis08/sim8085/commit/636861b7336ca0c904fd7e650a6a687f6097127c))

## [2.16.8](https://github.com/debjitbis08/sim8085/compare/v2.16.7...v2.16.8) (2025-06-24)


### Bug Fixes

* Fix ads.txt ([2e8e074](https://github.com/debjitbis08/sim8085/commit/2e8e07403ddad29d377b877a9e2bfb7bb454f38c))

## [2.16.7](https://github.com/debjitbis08/sim8085/compare/v2.16.6...v2.16.7) (2025-06-24)


### Bug Fixes

* Fix for adsense verification ([adf8b14](https://github.com/debjitbis08/sim8085/commit/adf8b145947b9bdb2ff2475a5adf7e78c4ab60fb))

## [2.16.6](https://github.com/debjitbis08/sim8085/compare/v2.16.5...v2.16.6) (2025-06-24)


### Bug Fixes

* Move adsense id to env vars ([af89879](https://github.com/debjitbis08/sim8085/commit/af89879852d4017a69648bcc5535fdaa10d0a1dd))

## [2.16.5](https://github.com/debjitbis08/sim8085/compare/v2.16.4...v2.16.5) (2025-06-23)


### Bug Fixes

* Add payment operations ([e8d1ec5](https://github.com/debjitbis08/sim8085/commit/e8d1ec5a7d57039bed3d31853505d50f83282de6))

## [2.16.4](https://github.com/debjitbis08/sim8085/compare/v2.16.3...v2.16.4) (2025-06-23)


### Bug Fixes

* Add tos and privacy link on homepage ([32005c5](https://github.com/debjitbis08/sim8085/commit/32005c50facd36bab47075e2f8254348092382bc))

## [2.16.3](https://github.com/debjitbis08/sim8085/compare/v2.16.2...v2.16.3) (2025-06-22)


### Bug Fixes

* Fix redirect of all pages ([6b524f6](https://github.com/debjitbis08/sim8085/commit/6b524f69d8d318fa76f12aa7e8be259dee2ab703))

## [2.16.2](https://github.com/debjitbis08/sim8085/compare/v2.16.1...v2.16.2) (2025-06-22)


### Bug Fixes

* Fix issues related to APIs ([20956ff](https://github.com/debjitbis08/sim8085/commit/20956ff3645cbc4b8ced342b4580695a060563f3))

## [2.16.1](https://github.com/debjitbis08/sim8085/compare/v2.16.0...v2.16.1) (2025-06-21)


### Bug Fixes

* Fix issue of reloading in left panel ([c2d4832](https://github.com/debjitbis08/sim8085/commit/c2d48322bb1b171114b5b0a7791633de957d3486))
* Remove close button from poster ([641f19a](https://github.com/debjitbis08/sim8085/commit/641f19a4ae00e663d5ea48cf4969db1fb3dd7d43))

# [2.16.0](https://github.com/debjitbis08/sim8085/compare/v2.15.5...v2.16.0) (2025-06-19)


### Features

* Allow fixed number of files in free tier ([0f97ea5](https://github.com/debjitbis08/sim8085/commit/0f97ea564eb258cec822b58391aff7b0fea6673e))

## [2.15.5](https://github.com/debjitbis08/sim8085/compare/v2.15.4...v2.15.5) (2025-06-18)


### Bug Fixes

* Fix showing file name on initial load ([1025d55](https://github.com/debjitbis08/sim8085/commit/1025d555fc5353b3230440824144b2f6eb54b48f))

## [2.15.4](https://github.com/debjitbis08/sim8085/compare/v2.15.3...v2.15.4) (2025-05-15)


### Bug Fixes

* Fix build ([2a4ef5a](https://github.com/debjitbis08/sim8085/commit/2a4ef5a2eca8c7f957b3515a956d44d5028e7c65))

## [2.15.3](https://github.com/debjitbis08/sim8085/compare/v2.15.2...v2.15.3) (2025-05-15)


### Bug Fixes

* Reduce cookie banner space ([7cd2b2e](https://github.com/debjitbis08/sim8085/commit/7cd2b2e98ec361451d6523b04b2accfd94f57612))
* Remove ending space in formatted code ([0b9d97c](https://github.com/debjitbis08/sim8085/commit/0b9d97c04ee1d067afe3dc040b27751f5c480ef4))
* Show errors on format failure ([b448317](https://github.com/debjitbis08/sim8085/commit/b448317b1fd895a7dd9b71c1fef131e714da1aa6))

## [2.15.2](https://github.com/debjitbis08/sim8085/compare/v2.15.1...v2.15.2) (2025-05-15)


### Bug Fixes

* Fix formatting of numbers ([b788046](https://github.com/debjitbis08/sim8085/commit/b78804601df4259af10453096f94032a79504c93))

## [2.15.1](https://github.com/debjitbis08/sim8085/compare/v2.15.0...v2.15.1) (2025-05-15)


### Bug Fixes

* Fix session detection ([a7b4181](https://github.com/debjitbis08/sim8085/commit/a7b4181b0f0d507c27048104a2507a3492bdd486))

# [2.15.0](https://github.com/debjitbis08/sim8085/compare/v2.14.5...v2.15.0) (2025-05-14)


### Bug Fixes

* Fix losing state in memory panel after tab inactive ([0e5da31](https://github.com/debjitbis08/sim8085/commit/0e5da316b295dff9ed79cdfcc8d4194789bd5dc3))
* Support more types of code in formatter ([d097133](https://github.com/debjitbis08/sim8085/commit/d097133b4fcd02026ccc9484c765119238f47a94))


### Features

* Add code formatter ([29b7db7](https://github.com/debjitbis08/sim8085/commit/29b7db777d38da9231a33b6629bd6b256b726081))

## [2.14.5](https://github.com/debjitbis08/sim8085/compare/v2.14.4...v2.14.5) (2025-05-11)


### Bug Fixes

* Fix natory popup timeout ([e86a5ab](https://github.com/debjitbis08/sim8085/commit/e86a5ab8f720cd25aec028f4345a08e8ab558c8d))

## [2.14.4](https://github.com/debjitbis08/sim8085/compare/v2.14.3...v2.14.4) (2025-05-09)


### Bug Fixes

* Fix styling ([65c7710](https://github.com/debjitbis08/sim8085/commit/65c77103acd26a9decc1c889ba65a661ae61f716))

## [2.14.3](https://github.com/debjitbis08/sim8085/compare/v2.14.2...v2.14.3) (2025-05-09)


### Bug Fixes

* Fix styling for natory popup on smaller screens ([03ca9f6](https://github.com/debjitbis08/sim8085/commit/03ca9f6d6906a9b47d563d82caf5e6637eeaed6d))

## [2.14.2](https://github.com/debjitbis08/sim8085/compare/v2.14.1...v2.14.2) (2025-05-09)


### Bug Fixes

* Fix natory image import ([cb2c561](https://github.com/debjitbis08/sim8085/commit/cb2c561d5bdda02d60691138196f7f20157662a1))

## [2.14.1](https://github.com/debjitbis08/sim8085/compare/v2.14.0...v2.14.1) (2025-05-09)


### Bug Fixes

* Improve activity tracking ([07565dc](https://github.com/debjitbis08/sim8085/commit/07565dc8111692f21fef475000b4f2c9caa9d69a))

# [2.14.0](https://github.com/debjitbis08/sim8085/compare/v2.13.3...v2.14.0) (2025-05-09)


### Features

* Place natory banner ([7934d5f](https://github.com/debjitbis08/sim8085/commit/7934d5f97902cd1bd65232b3edfbc4a95bc7024e))

## [2.13.3](https://github.com/debjitbis08/sim8085/compare/v2.13.2...v2.13.3) (2025-05-09)


### Bug Fixes

* Fix CSS build issue ([867500f](https://github.com/debjitbis08/sim8085/commit/867500fdcf8616f38fc986641027af08e5acccf6))

## [2.13.2](https://github.com/debjitbis08/sim8085/compare/v2.13.1...v2.13.2) (2025-05-09)


### Bug Fixes

* Minor UX improvements ([79fc251](https://github.com/debjitbis08/sim8085/commit/79fc251ec04510381502689560fc5959b552b3a5))

## [2.13.1](https://github.com/debjitbis08/sim8085/compare/v2.13.0...v2.13.1) (2025-05-09)


### Bug Fixes

* Fix interrupt priority order ([709a5e5](https://github.com/debjitbis08/sim8085/commit/709a5e54ac240d8c0c8e17f3e7f93a4638f2e4fd))
* Fix some styles for mobile ([e82b430](https://github.com/debjitbis08/sim8085/commit/e82b4302b3f2b2ca59122d41e76659610b3f3d9e))

# [2.13.0](https://github.com/debjitbis08/sim8085/compare/v2.12.3...v2.13.0) (2025-05-08)


### Bug Fixes

* Simplify panel expansion ([3c22dd1](https://github.com/debjitbis08/sim8085/commit/3c22dd1fc1e6afbf5a915f1d903b8edb25bbf0b4))


### Features

* Add interrupt trigger control ([e83c064](https://github.com/debjitbis08/sim8085/commit/e83c06453b36dcf3e889944c6efcc712e7cc16c9))

# [2.13.0](https://github.com/debjitbis08/sim8085/compare/v2.12.3...v2.13.0) (2025-05-08)


### Bug Fixes

* Simplify panel expansion ([3c22dd1](https://github.com/debjitbis08/sim8085/commit/3c22dd1fc1e6afbf5a915f1d903b8edb25bbf0b4))


### Features

* Add interrupt trigger control ([e83c064](https://github.com/debjitbis08/sim8085/commit/e83c06453b36dcf3e889944c6efcc712e7cc16c9))

# [2.13.0](https://github.com/debjitbis08/sim8085/compare/v2.12.3...v2.13.0) (2025-05-08)


### Features

* Add interrupt trigger control ([e83c064](https://github.com/debjitbis08/sim8085/commit/e83c06453b36dcf3e889944c6efcc712e7cc16c9))

## [2.12.3](https://github.com/debjitbis08/sim8085/compare/v2.12.2...v2.12.3) (2025-05-07)


### Bug Fixes

* Make memory & IO access more reliable ([2efa5ec](https://github.com/debjitbis08/sim8085/commit/2efa5ece6df59cfd468c03da9bb3f52399043dcf))

## [2.12.2](https://github.com/debjitbis08/sim8085/compare/v2.12.1...v2.12.2) (2025-05-07)


### Bug Fixes

* Fix changelog styling ([38cae87](https://github.com/debjitbis08/sim8085/commit/38cae877c6911d8d93d0512d0f1dd30885156a27))
* Fix large footer styling ([f1d81d2](https://github.com/debjitbis08/sim8085/commit/f1d81d2e9dfa90909a9cd0efcbc01881724e83be))
* Fix styling for left and right panels ([eb4ff2c](https://github.com/debjitbis08/sim8085/commit/eb4ff2c329bafe05dc575f24c27ea341b970ef8b))


### Performance Improvements

* Further improve initial load time ([64ec766](https://github.com/debjitbis08/sim8085/commit/64ec766e3a2341a90e4eb95db9e13460ff8d3150))
* Load simulator only when required ([2da35b3](https://github.com/debjitbis08/sim8085/commit/2da35b3a19f8dec3839d4a6023449e02abcde5b4))

## [2.12.1](https://github.com/debjitbis08/sim8085/compare/v2.12.0...v2.12.1) (2025-05-06)


### Bug Fixes

* Fix horizontal scroll issue caused by footer ([8918dd3](https://github.com/debjitbis08/sim8085/commit/8918dd3fcfc39bb9dd511597decb8d44bafc56e9))
* Fix the page scroll issue caused by the right panel when a code line is long ([f26032a](https://github.com/debjitbis08/sim8085/commit/f26032a2a582ab5b94b8339c0e93e2a03e62a118))

# [2.12.0](https://github.com/debjitbis08/sim8085/compare/v2.11.3...v2.12.0) (2025-05-06)


### Features

* Add RIM/SIM instruction support ([e89e0df](https://github.com/debjitbis08/sim8085/commit/e89e0df08157f426e7c4f47e2b5ae21dd20815b4))
* Add RST instruction and interrupts ([bda3395](https://github.com/debjitbis08/sim8085/commit/bda339597f86747dec451e6d1d889bf7532b3b7d))
* Add SIM/RIM to number converter tool ([6015f86](https://github.com/debjitbis08/sim8085/commit/6015f86d5e00c1b4cc9c34378f81e00682b11818))

## [2.11.3](https://github.com/debjitbis08/sim8085/compare/v2.11.2...v2.11.3) (2025-05-06)


### Bug Fixes

* Remove supabase requirement ([a21d2be](https://github.com/debjitbis08/sim8085/commit/a21d2be304ce9d6da2a95177f7de0d437d224194))

## [2.11.2](https://github.com/debjitbis08/sim8085/compare/v2.11.1...v2.11.2) (2025-05-05)


### Bug Fixes

* Fix changelog styling for smaller screens ([1cc7be0](https://github.com/debjitbis08/sim8085/commit/1cc7be0b3e1ca7648470d0a8f50c2ba5f305e01d))
* Fix icon order in Actions ([9ab4727](https://github.com/debjitbis08/sim8085/commit/9ab4727db0d2954a02bcf5bd25837cdb78703501))
* Fix login page logo on iPhone Safari ([f16fca1](https://github.com/debjitbis08/sim8085/commit/f16fca1f4d24cc500252a727ac599fbc9f9c20cc))
* Fix styling for tips ([dd48d40](https://github.com/debjitbis08/sim8085/commit/dd48d40c1b6313907b7596f5169dcfca33750b44))


### Performance Improvements

* Remove unused Google fonts ([af0227d](https://github.com/debjitbis08/sim8085/commit/af0227dced0b87c2d1dd16ac7b4238a5ae15dcee))

## [2.11.1](https://github.com/debjitbis08/sim8085/compare/v2.11.0...v2.11.1) (2025-05-05)


### Bug Fixes

* Fix actions layout on mobile ([026ed60](https://github.com/debjitbis08/sim8085/commit/026ed60e0a751cec61e80091e68a8a7c707dda77))

# [2.11.0](https://github.com/debjitbis08/sim8085/compare/v2.10.3...v2.11.0) (2025-05-05)


### Features

* Add toolbox panel ([4a6b51d](https://github.com/debjitbis08/sim8085/commit/4a6b51d6f9f2340a7ebd118e95ed8d8c1d2850b7))

## [2.10.3](https://github.com/debjitbis08/sim8085/compare/v2.10.2...v2.10.3) (2025-05-05)


### Performance Improvements

* Improve loading performance ([ea888ff](https://github.com/debjitbis08/sim8085/commit/ea888ff82fb99b9605dc6b28db6ab3998a75653c))

## [2.10.2](https://github.com/debjitbis08/sim8085/compare/v2.10.1...v2.10.2) (2025-05-05)


### Performance Improvements

* Improve loading performance ([f3cab43](https://github.com/debjitbis08/sim8085/commit/f3cab43b0a04a99a1d953164bfe360b091df6fcf))

## [2.10.1](https://github.com/debjitbis08/sim8085/compare/v2.10.0...v2.10.1) (2025-05-05)


### Bug Fixes

* Fix CSS build ([9c3d122](https://github.com/debjitbis08/sim8085/commit/9c3d122f4950edaae10a08310e5d3415df1da131))

# [2.10.0](https://github.com/debjitbis08/sim8085/compare/v2.9.1...v2.10.0) (2025-05-05)


### Bug Fixes

* Fix documentation path ([7fa4b69](https://github.com/debjitbis08/sim8085/commit/7fa4b69cc207cd5649f17761ae02a820a813f238))


### Features

* Add LED Array connected to J3 ([b9bf783](https://github.com/debjitbis08/sim8085/commit/b9bf783b304b4c043af30338dddb4e4464f7c311))

## [2.9.1](https://github.com/debjitbis08/sim8085/compare/v2.9.0...v2.9.1) (2025-05-03)


### Bug Fixes

* Fix posthog ([9fefa74](https://github.com/debjitbis08/sim8085/commit/9fefa748bb7381c0be50860ca64a47e1a0f447fa))

# [2.9.0](https://github.com/debjitbis08/sim8085/compare/v2.8.0...v2.9.0) (2025-05-03)


### Features

* Add support to run programs with real instruction timing ([b52ba8f](https://github.com/debjitbis08/sim8085/commit/b52ba8fa32b4ee706032bcd03b75d80d80063302))
* Support long running programs ([2cbd6c2](https://github.com/debjitbis08/sim8085/commit/2cbd6c2448d8884299bd26895f152321f1547cfe))

# [2.8.0](https://github.com/debjitbis08/sim8085/compare/v2.7.4...v2.8.0) (2025-04-23)


### Features

* Support multiple labels for single statement ([0d6d12e](https://github.com/debjitbis08/sim8085/commit/0d6d12e9079a04a5ea48aa6d88b02887d590bdf2))

## [2.7.4](https://github.com/debjitbis08/sim8085/compare/v2.7.3...v2.7.4) (2025-04-21)


### Bug Fixes

* Show errors for non-ASCII characters for line ([00b6d91](https://github.com/debjitbis08/sim8085/commit/00b6d91355aeb667140011025f1ff4fa22b8b155))

## [2.7.3](https://github.com/debjitbis08/sim8085/compare/v2.7.2...v2.7.3) (2025-04-21)


### Bug Fixes

* Fix assembling of some programs ([8def886](https://github.com/debjitbis08/sim8085/commit/8def8863770f29f9a9f2bceea64bfc6e2b4da699))

## [2.7.2](https://github.com/debjitbis08/sim8085/compare/v2.7.1...v2.7.2) (2025-04-19)


### Bug Fixes

* Improve error message for non-ASCII characters in code ([ac0c76d](https://github.com/debjitbis08/sim8085/commit/ac0c76daf6712ccc96985db20e6469296fd47fb6))
* Minor changes ([43524c6](https://github.com/debjitbis08/sim8085/commit/43524c69c25f1006122db371067a77ea11580518))

## [2.7.1](https://github.com/debjitbis08/sim8085/compare/v2.7.0...v2.7.1) (2025-02-14)


### Bug Fixes

* Fix build ([69f3fb9](https://github.com/debjitbis08/sim8085/commit/69f3fb97ec99a459969cc425df9611dcb1349d82))

# [2.7.0](https://github.com/debjitbis08/sim8085/compare/v2.6.2...v2.7.0) (2025-02-14)


### Features

* Add video demo ([b5b5a9c](https://github.com/debjitbis08/sim8085/commit/b5b5a9cbbb4b6b6e155d8ea48a39a892f12af1fd))

## [2.6.2](https://github.com/debjitbis08/sim8085/compare/v2.6.1...v2.6.2) (2025-02-14)


### Bug Fixes

* Fix donate page title ([908c11d](https://github.com/debjitbis08/sim8085/commit/908c11d763aa4a370733a5536c90825b69fbfbb7))

## [2.6.1](https://github.com/debjitbis08/sim8085/compare/v2.6.0...v2.6.1) (2024-12-02)


### Bug Fixes

* Fix tips modal height ([cbecf70](https://github.com/debjitbis08/sim8085/commit/cbecf708cff62b480ef14928dec0c2c2c2ada130))

# [2.6.0](https://github.com/debjitbis08/sim8085/compare/v2.5.2...v2.6.0) (2024-12-01)


### Bug Fixes

* Give option to continue without login ([fb6f1bd](https://github.com/debjitbis08/sim8085/commit/fb6f1bd6ccce774fc0c05ec12aee38a57a511f67))
* Improve editing of memory and registers ([8c9c504](https://github.com/debjitbis08/sim8085/commit/8c9c50460ad3809565880a714d93937610767289))


### Features

* Add tips ([007f0b0](https://github.com/debjitbis08/sim8085/commit/007f0b0c2a51ff245b9a47c4b52f7cd125da6b8d))

## [2.5.2](https://github.com/debjitbis08/sim8085/compare/v2.5.1...v2.5.2) (2024-12-01)


### Bug Fixes

* Fix donate link in mobile header ([256773d](https://github.com/debjitbis08/sim8085/commit/256773de8e606bfbb66f18ffb66822ac739fba18))
* New donate button ([7e4fed8](https://github.com/debjitbis08/sim8085/commit/7e4fed89b1acc775541b9a9f35fc774de2f95509))

## [2.5.1](https://github.com/debjitbis08/sim8085/compare/v2.5.0...v2.5.1) (2024-11-30)


### Bug Fixes

* Fix donate page build ([71d462b](https://github.com/debjitbis08/sim8085/commit/71d462b35a9ad07b1d20d81f49ff1f465834d9b3))

# [2.5.0](https://github.com/debjitbis08/sim8085/compare/v2.4.7...v2.5.0) (2024-11-29)


### Bug Fixes

* Fix height of assembled section ([4f94610](https://github.com/debjitbis08/sim8085/commit/4f946105e9cfa52c004a8069d63bc9f4922ee1f5))
* Fix highlight for labels starting with @ or ? ([c3a0ef1](https://github.com/debjitbis08/sim8085/commit/c3a0ef1d5f6ac28e3e648f40c3bdd4ab3d7843bb))
* Give more space to machine code columns ([2908056](https://github.com/debjitbis08/sim8085/commit/290805693f2d1bceb68acef964f52ccdecf809ab))


### Features

* Add SP and PC register display ([a793484](https://github.com/debjitbis08/sim8085/commit/a793484a2579153c308b992ddfbbc06640dc9ec7))

## [2.4.7](https://github.com/debjitbis08/sim8085/compare/v2.4.6...v2.4.7) (2024-11-29)


### Bug Fixes

* Fix issues found in unit tests ([1a1fc0b](https://github.com/debjitbis08/sim8085/commit/1a1fc0b50e065d7f8f807668eb484ce6c626cd9f))

## [2.4.6](https://github.com/debjitbis08/sim8085/compare/v2.4.5...v2.4.6) (2024-11-26)


### Bug Fixes

* Fix cookie banner on larger screen ([c3be0dc](https://github.com/debjitbis08/sim8085/commit/c3be0dc4bd92291b6db67be8cd38646c227757b2))
* Fix stax and ldax instruction assembling ([4170d0a](https://github.com/debjitbis08/sim8085/commit/4170d0adf10fa886ad9187f119a38fe3c91a46a7))

## [2.4.5](https://github.com/debjitbis08/sim8085/compare/v2.4.4...v2.4.5) (2024-11-25)


### Bug Fixes

* Fix cookie banner on mobile ([f5229f9](https://github.com/debjitbis08/sim8085/commit/f5229f9fa09b20075a60522686e6fafe42be7465))

## [2.4.4](https://github.com/debjitbis08/sim8085/compare/v2.4.3...v2.4.4) (2024-11-25)


### Bug Fixes

* Improve error for some instructions ([59c7959](https://github.com/debjitbis08/sim8085/commit/59c795983e3bb48946c4cb4a06bcd42cfb595171))
* Improve mobile layout for right panel ([b058c61](https://github.com/debjitbis08/sim8085/commit/b058c6114592882e41153ab74ae74b3799787bad))

## [2.4.3](https://github.com/debjitbis08/sim8085/compare/v2.4.2...v2.4.3) (2024-11-25)


### Bug Fixes

* Improve bottom icon size on mobile ([2e7de8a](https://github.com/debjitbis08/sim8085/commit/2e7de8a92e6054678abf38a21a0c038d299922d2))

## [2.4.2](https://github.com/debjitbis08/sim8085/compare/v2.4.1...v2.4.2) (2024-11-25)


### Bug Fixes

* Improve mobile layout ([b8ea11c](https://github.com/debjitbis08/sim8085/commit/b8ea11c9a1049f8bc8a2ca34d736ae5d654b3f64))

## [2.4.1](https://github.com/debjitbis08/sim8085/compare/v2.4.0...v2.4.1) (2024-11-24)


### Bug Fixes

* Fix migration of code storage ([5bd3c11](https://github.com/debjitbis08/sim8085/commit/5bd3c11c7b3a53c0814f403e1f21325fcbf69f1f))

# [2.4.0](https://github.com/debjitbis08/sim8085/compare/v2.3.6...v2.4.0) (2024-11-24)


### Bug Fixes

* Add collapsed menu on mobile ([21456d1](https://github.com/debjitbis08/sim8085/commit/21456d19a4dae22963bbe9102dd4b08244553200))
* Fix the height of the coding area ([87f6aae](https://github.com/debjitbis08/sim8085/commit/87f6aae8b97634951fee556e867b7dce125e68b8))
* Stop text selection on panel resize ([a724c8d](https://github.com/debjitbis08/sim8085/commit/a724c8d13de3ae5420e1ff3f597b4b0fdaaf6769))


### Features

* Add login ([38399f1](https://github.com/debjitbis08/sim8085/commit/38399f115fd676201cdb4fd4a1a9ec187a886899))
* Add storage ([6141c9c](https://github.com/debjitbis08/sim8085/commit/6141c9c692b8997c383163fe6cbf06a3dabff9a0))

## [2.3.6](https://github.com/debjitbis08/sim8085/compare/v2.3.5...v2.3.6) (2024-11-19)


### Bug Fixes

* Change right panel heading to reduce confusion ([182e2e5](https://github.com/debjitbis08/sim8085/commit/182e2e5795ff1cb1ff5d59cd2e72265359b17e88))
* Fix heading for right panel ([11233c3](https://github.com/debjitbis08/sim8085/commit/11233c3ed5265862b65a64eff94983ba60e097ee))
* Improve right panel layout ([f66bef2](https://github.com/debjitbis08/sim8085/commit/f66bef2f2e5385d6b5fcc836fdff835c90c48621))

## [2.3.5](https://github.com/debjitbis08/sim8085/compare/v2.3.4...v2.3.5) (2024-11-18)


### Bug Fixes

* Fix resizing of right panel ([a2188c1](https://github.com/debjitbis08/sim8085/commit/a2188c10e858e3300da7ce4dc3af11a80c871c48))

## [2.3.4](https://github.com/debjitbis08/sim8085/compare/v2.3.3...v2.3.4) (2024-11-17)


### Bug Fixes

* Collapse right panel on small width ([0f5ea85](https://github.com/debjitbis08/sim8085/commit/0f5ea858b0c32b501d5fd98772ef3cbc1b213259))
* Increase clickable area for right panel icons ([ca709a3](https://github.com/debjitbis08/sim8085/commit/ca709a33e4a8655253c09362686e71271c77f817))
* Remove breakpoint gutter from editor ([bf7a055](https://github.com/debjitbis08/sim8085/commit/bf7a0558727702b99c3825ea39ce144b2a83098a))

## [2.3.3](https://github.com/debjitbis08/sim8085/compare/v2.3.2...v2.3.3) (2024-11-16)


### Bug Fixes

* Fix offline mode ([2bddf96](https://github.com/debjitbis08/sim8085/commit/2bddf962a365cdae6d810f4cf0ed0d59d74dbc29))
* Improve left panel collapse UX ([a33588f](https://github.com/debjitbis08/sim8085/commit/a33588f77bcd8be944621580a5c473436d185819))

## [2.3.2](https://github.com/debjitbis08/sim8085/compare/v2.3.1...v2.3.2) (2024-11-16)


### Bug Fixes

* Add cue for assembled section content on mobile ([3b90fd0](https://github.com/debjitbis08/sim8085/commit/3b90fd0ba541c1ff2088e1f6753b1e333820640f))

## [2.3.1](https://github.com/debjitbis08/sim8085/compare/v2.3.0...v2.3.1) (2024-11-15)


### Bug Fixes

* Improve mobile styling ([86de784](https://github.com/debjitbis08/sim8085/commit/86de784d78658a5dae516e695a360acfc651e45a))

# [2.3.0](https://github.com/debjitbis08/sim8085/compare/v2.2.1...v2.3.0) (2024-11-15)


### Features

* Mobile support and minor space adjustments ([f4a7f10](https://github.com/debjitbis08/sim8085/commit/f4a7f10fec3b838745a91f85f2d45c9c39ac2a81))

## [2.2.1](https://github.com/debjitbis08/sim8085/compare/v2.2.0...v2.2.1) (2024-11-15)


### Bug Fixes

* Fix cookie consent banner colors ([ecf1605](https://github.com/debjitbis08/sim8085/commit/ecf16051af6608102ff8d2a2bf095a57e401ffa5))

# [2.2.0](https://github.com/debjitbis08/sim8085/compare/v2.1.0...v2.2.0) (2024-11-15)


### Bug Fixes

* Fix display for CPU for very small heights ([adc1022](https://github.com/debjitbis08/sim8085/commit/adc10223fb63ce05964c7118ee7f1686b15340e9))
* Fix handling PC Start value input ([188f0fe](https://github.com/debjitbis08/sim8085/commit/188f0febfac1b97efb7103831df4108204a7402d)), closes [#69](https://github.com/debjitbis08/sim8085/issues/69)
* Hide broken theme switcher before load ([b6956ae](https://github.com/debjitbis08/sim8085/commit/b6956aed5d6d28c3474755d070df740a6fe768b5))
* Mobile layout improvements ([0c3cdcb](https://github.com/debjitbis08/sim8085/commit/0c3cdcb889798fed9049f3e2d427d2815c205041))


### Features

* Add multi theme support ([738792a](https://github.com/debjitbis08/sim8085/commit/738792ae7028fe2ba733be9698546edd14a4e354))
* Add tooltips to right panel icons ([bdcd488](https://github.com/debjitbis08/sim8085/commit/bdcd4888705f3d092ccaca2955f2c9b04de95a81))
* Larger footer on some pages ([9ed4de0](https://github.com/debjitbis08/sim8085/commit/9ed4de03e1acd5ecaa247a4c3d5398cc9a229ae1))
* Show hide right panel support ([f377236](https://github.com/debjitbis08/sim8085/commit/f37723621e9d5da5d06d291f49b90d279ed4c8f7))

# [2.2.0](https://github.com/debjitbis08/sim8085/compare/v2.1.0...v2.2.0) (2024-11-13)


### Bug Fixes

* Fix display for CPU for very small heights ([adc1022](https://github.com/debjitbis08/sim8085/commit/adc10223fb63ce05964c7118ee7f1686b15340e9))
* Fix handling PC Start value input ([188f0fe](https://github.com/debjitbis08/sim8085/commit/188f0febfac1b97efb7103831df4108204a7402d)), closes [#69](https://github.com/debjitbis08/sim8085/issues/69)
* Hide broken theme switcher before load ([b6956ae](https://github.com/debjitbis08/sim8085/commit/b6956aed5d6d28c3474755d070df740a6fe768b5))
* Mobile layout improvements ([0c3cdcb](https://github.com/debjitbis08/sim8085/commit/0c3cdcb889798fed9049f3e2d427d2815c205041))


### Features

* Larger footer on some pages ([9ed4de0](https://github.com/debjitbis08/sim8085/commit/9ed4de03e1acd5ecaa247a4c3d5398cc9a229ae1))
* Show hide right panel support ([f377236](https://github.com/debjitbis08/sim8085/commit/f37723621e9d5da5d06d291f49b90d279ed4c8f7))
