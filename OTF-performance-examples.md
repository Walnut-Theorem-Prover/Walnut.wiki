Here are some examples where the OTF algorithms significantly outperform standard Subset Construction.
Many more can be found in our [OTF benchmark GitHub](https://github.com/jn1z/OTF_benchmarks/blob/main/walnut.md).

Note that several of these perform much better in more recent versions of Walnut. But even then, OTF outperforms Subset Construction.

* `testXXXX` systems from [https://arxiv.org/abs/2310.15064](https://arxiv.org/abs/2310.15064)
  * 50-100s, < 16GB with OTF-CCLS, versus ~75,000s and 350GB with Subset Construction (and earlier version of Walnut)
* `agrees` from [http://dx.doi.org/10.4153/S0008414X23000342](http://dx.doi.org/10.4153/S0008414X23000342)
  * <1s, < 16GB with OTF-CCLS, versus ~87,000s and 120GB with Subset Construction (and earlier version of Walnut)
* `pisotlargepow` from [https://arxiv.org/abs/2206.01776](https://arxiv.org/abs/2206.01776)
  * <10s, < 16GB with OTF-CCLS, versus 1,200s and 90GB with Subset Construction (and earlier version of Walnut)
