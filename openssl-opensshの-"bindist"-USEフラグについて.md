opensslにbindistフラグがついていると、特許に抵触する可能性がある暗号アルゴリズム（EC）が削除される。これは Gentooのデフォルトとなっている。

https://ja.wikipedia.org/wiki/%E6%A5%95%E5%86%86%E6%9B%B2%E7%B7%9A%E6%9A%97%E5%8F%B7%E3%81%AE%E7%89%B9%E8%A8%B1

しかしながら近年、他のディストリビューションでは EHを含んだ OpenSSLを提供するようになっているので法的リスクは低いと判断されているのかもしれない

参考: Fedoraでの議論
https://bugzilla.redhat.com/show_bug.cgi?id=319901

Walbrix本体については、少なくともEC暗号を必要とするパッケージ(例えば nodejs)を含まないので bindist USEフラグを削除しない。