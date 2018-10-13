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
* SafariはTRが低い一方で、macintoshはTRが高い、iOSは低い、という傾向が見られる。そのため、この３データは組み合わせてgroup by した結果で追加分析が必要。
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/browser_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/browser_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/operatingSystem_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/operatingSystem_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/isMobile_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/isMobile_TR.png)
  
