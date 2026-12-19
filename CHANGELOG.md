# Changelog

## [0.1.2](https://github.com/SpechtLabs/urlshortener/compare/v0.1.1...v0.1.2) (2026-12-19)


### Bug Fixes

* **api:** list no shortlinks for a user who owns none, rather than failing ([f82c373](https://github.com/SpechtLabs/urlshortener/commit/f82c3736b128a597e6055b53d6001ba74676569a))
* **controller:** update an existing redirect Ingress instead of failing on it ([f82c373](https://github.com/SpechtLabs/urlshortener/commit/f82c3736b128a597e6055b53d6001ba74676569a))
* **deps:** update go modules ([#189](https://github.com/SpechtLabs/urlshortener/issues/189)) ([68a4429](https://github.com/SpechtLabs/urlshortener/commit/68a442916f1d792ea142ac872feea7ddf34cfb86))
* **deps:** update go modules ([#284](https://github.com/SpechtLabs/urlshortener/issues/284)) ([8945baa](https://github.com/SpechtLabs/urlshortener/commit/8945baa9c374568455331bedf411f0f9da08ac93))
* **deps:** update go modules ([#293](https://github.com/SpechtLabs/urlshortener/issues/293)) ([d3b0da0](https://github.com/SpechtLabs/urlshortener/commit/d3b0da03103f01a3628780a99cd377025ae50a21))
* **deps:** update go modules ([#306](https://github.com/SpechtLabs/urlshortener/issues/306)) ([cd9632d](https://github.com/SpechtLabs/urlshortener/commit/cd9632da0d932fef1e7767d5f4abf4883a41eb17))
* **deps:** update go modules ([#316](https://github.com/SpechtLabs/urlshortener/issues/316)) ([2296a6f](https://github.com/SpechtLabs/urlshortener/commit/2296a6f8ef54e9c48ad2a16bcebf670b7ab33a68))
* **deps:** update Go modules, Kubernetes 0.37 and controller-runtime 0.25 included ([#183](https://github.com/SpechtLabs/urlshortener/issues/183)) ([2c6039b](https://github.com/SpechtLabs/urlshortener/commit/2c6039bd5b9afdf1f3d0df5b272f5feab0e3cdd2))
* **deps:** update kubernetes libraries to v0.37.2 ([#233](https://github.com/SpechtLabs/urlshortener/issues/233)) ([588a5c7](https://github.com/SpechtLabs/urlshortener/commit/588a5c7c38a0a95198675c1b581575471beb5708))
* **deps:** update kubernetes libraries to v0.37.3 ([#276](https://github.com/SpechtLabs/urlshortener/issues/276)) ([6785a0f](https://github.com/SpechtLabs/urlshortener/commit/6785a0f28f4bad6433e82001ac091b31556d8352))
* **deps:** update kubernetes libraries to v0.37.4 ([#294](https://github.com/SpechtLabs/urlshortener/issues/294)) ([5d5063c](https://github.com/SpechtLabs/urlshortener/commit/5d5063c069a70f1b2ee7c491b0e24a7df9ddc04a))
* **deps:** update module github.com/gin-contrib/zap to v1.1.10 ([#236](https://github.com/SpechtLabs/urlshortener/issues/236)) ([62db911](https://github.com/SpechtLabs/urlshortener/commit/62db9118aeee5dd1f8d20fc6f7d634776c3e4cc3))
* **deps:** update module github.com/gin-contrib/zap to v1.1.11 ([#248](https://github.com/SpechtLabs/urlshortener/issues/248)) ([af77150](https://github.com/SpechtLabs/urlshortener/commit/af77150591c98b6bf6402aac65dd20015c2aaf43))
* **deps:** update module github.com/gin-contrib/zap to v1.1.6 ([#164](https://github.com/SpechtLabs/urlshortener/issues/164)) ([f83131c](https://github.com/SpechtLabs/urlshortener/commit/f83131c650c06d4a3c9e12c7b5b2d0e35605c9da))
* **deps:** update module github.com/onsi/ginkgo/v2 to v2.33.1 ([#196](https://github.com/SpechtLabs/urlshortener/issues/196)) ([cd1dac8](https://github.com/SpechtLabs/urlshortener/commit/cd1dac8e1f4cd2a0e98080352b45d5e2f3585a13))
* **deps:** update module github.com/onsi/ginkgo/v2 to v2.34.0 ([#241](https://github.com/SpechtLabs/urlshortener/issues/241)) ([d55b9ef](https://github.com/SpechtLabs/urlshortener/commit/d55b9efd1c5289d12a3bfa93ce5beb45fb8dc881))
* **deps:** update module github.com/onsi/ginkgo/v2 to v2.37.0 ([#299](https://github.com/SpechtLabs/urlshortener/issues/299)) ([75ec11c](https://github.com/SpechtLabs/urlshortener/commit/75ec11c9d087f57977762fb88145501b0bffc0a2))
* **deps:** update module github.com/onsi/gomega to v1.46.0 ([#310](https://github.com/SpechtLabs/urlshortener/issues/310)) ([b2b3a5c](https://github.com/SpechtLabs/urlshortener/commit/b2b3a5cf896fda120a5793261a7509c52137431b))
* **deps:** update module github.com/prometheus/client_golang to v1.25.0 ([#194](https://github.com/SpechtLabs/urlshortener/issues/194)) ([234e79a](https://github.com/SpechtLabs/urlshortener/commit/234e79a4263b1b7a70f9864a14d360d1cba3f21a))
* **deps:** update module github.com/spechtlabs/go-gin-prometheus to v0.1.3 ([#203](https://github.com/SpechtLabs/urlshortener/issues/203)) ([ece6f28](https://github.com/SpechtLabs/urlshortener/commit/ece6f2839cb7aa8af6617e663f26e9c4b9890bda))
* **deps:** update module github.com/spechtlabs/go-otel-utils/otelprovider to v0.0.15 ([#153](https://github.com/SpechtLabs/urlshortener/issues/153)) ([2779dc0](https://github.com/SpechtLabs/urlshortener/commit/2779dc0386c5e1195e39a387f656f681edc2bfc6))
* **deps:** update module github.com/spechtlabs/go-otel-utils/otelzap to v0.0.15 ([#160](https://github.com/SpechtLabs/urlshortener/issues/160)) ([5f561ac](https://github.com/SpechtLabs/urlshortener/commit/5f561ac3a6dbf4b31638c51ac6febb56f23d3a79))
* **deps:** update module github.com/swaggo/gin-swagger to v1.6.1 ([#161](https://github.com/SpechtLabs/urlshortener/issues/161)) ([b5ee65f](https://github.com/SpechtLabs/urlshortener/commit/b5ee65fcd55cff09351e1fd9e46705f01ee8fb13))
* **deps:** update module sigs.k8s.io/controller-runtime to v0.25.3 ([#262](https://github.com/SpechtLabs/urlshortener/issues/262)) ([d057275](https://github.com/SpechtLabs/urlshortener/commit/d057275403cdbcc3e9029a5ebb00b1ad000dd114))
* serve shortlinks and the API alongside the controller, on --bind-address ([f82c373](https://github.com/SpechtLabs/urlshortener/commit/f82c3736b128a597e6055b53d6001ba74676569a))
