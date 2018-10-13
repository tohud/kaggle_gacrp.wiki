traindataについて、項目別のデータ件数分布と、項目値別のtransactionRevenueの平均値を整理する。
  
　※画像はwikiをgit cloneして適当な場所に追加してpush。
## channelGrouping

![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/channelGrouping_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/channelGrouping_TR.png)

## visitNumber
* visitNumberが多いほどTRも高い。
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/visitNumber_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/visitNumber_TR.png)

## browser関連
* SafariはTRが低い一方で、macintoshはTRが高い、iOSは低い、という傾向が見られる。
* **これらを組み合わせてgroup by した結果で追加分析** するのがよさそう。
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/browser_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/browser_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/operatingSystem_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/operatingSystem_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/isMobile_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/isMobile_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/isMobile_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/isMobile_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/deviceCategory_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/deviceCategory_TR.png)
  
# continent関連
  
* 北アメリカ（US、カナダ）、および日本のTRが高い一方で、ロンドンは低い
* 基本的にはGDPを引っ張ってくるのが良さそうなものの、必ずしもそれだけではない。
* **ロンドン/それ以外とで、他の要素がどうなっているかを調べる**ことで、GDPを使っていいかを判断。。
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/continent_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/continent_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/subContinent_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/subContinent_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/country_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/country_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/region_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/region_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/metro_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/metro_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/city_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/city_TR.png)
  
