traindataについて、項目別のデータ件数分布と、項目値別のtransactionRevenueの平均値を整理する。
  
　※画像はwikiをgit cloneして適当な場所に追加してpush。
  
参考資料：[googleAnalyticsの項目説明ページ](https://support.google.com/analytics/answer/3437719?hl=ja)
  
## channelGrouping
  
* displayが明らかにTRが高い。一方でsocialは低い。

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
  
# networkDomain
  
* アクセスしているユーザが使用しているプロバイダ。大手企業で自社ドメインを社内に割り当てている場合は企業なども。
* comcatbusiness.netがTR高い。これは一般的なプロバイダの模様。例えばisMobileあたりでバイアスかかっているだけでは。
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/networkDomain_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/networkDomain_TR.png)
  
# hits,pageview,bounces,newVisits
  
* hits,pageviewが大きいほどTRが大きいという傾向が明らか。
* hitsの意味はよくわからない。
* bouncesが1だとTRは発生していない。bouncesとは表示されたページを見てそのまま立ち去ったかどうか。
* bouncesはKOファクターということなので取り込む必要ある。
* newVisitsでないほうがTRが高い。

![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/hits_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/hits_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/pageview_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/pageview_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/bounces_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/bounces_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/newVisits_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/newVisits_TR.png)
  
# campaign関連
  
* 
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/campaign_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/campaign_TR.png)
  
* sourceを見ると、メール、dfa(double click for advertiser)がTR高い。検索エンジンやSNSからだと低い。
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/source_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/source_TR.png)
  
* 掲載メディア。cpm(ディスプレイ広告)はTR高い。
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/medium_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/medium_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/keyword_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/keyword_TR.png)
  
# isTrueDirect
  
* TRUE(ブックマークなど。キャンペーンの一部もこうなっているらしい)の場合はTR高い。
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/isTrueDirect_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/isTrueDirect_TR.png)
  
# その他adwords
  
* 全般的に無視してよさそう。
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/referralPath_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/referralPath_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/adContent_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/adContent_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/campaignCode_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/campaignCode_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/adwordsClickInfo_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/adwordsClickInfo_TR.png)
  
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/adwordsClickInfoSlot_count.png)
![](https://github.com/tohud/kaggle_gacrp/wiki/images/011_EDA/adwordsClickInfoSlot_TR.png)
  

