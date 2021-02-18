# 성능

저는 [엔진](https://github.com/Riey/kime-engine-bench) 벤치마크와 (libhangul랑 비교) [gtk](https://github.com/Riey/korean-ime-benchmark) immodule 벤치마크를 만들었습니다 (uim, fcitx, ibus랑 비교)

이것들은 완벽하진 않지만 둘다 비교대상보다 몇배정도 빠르게 나옵니다.

## 왜 이런 결과가 나오는가?

주된 이유는 kime은 다른 입력기들과 비교해서 작다는겁니다 아직 기능이 부족하니 추가하면서 느려질수도 있겠죠

또한 한국어만을 대상으로 구현한것도 있는데 한국어는 입력방식이 비교적 단순하므로 더 효율적인 구조를 가지게 할수 있습니다