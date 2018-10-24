今回は "今年のプロ野球の試合結果"を例として scrapy による Web クローラーを作成してみます。

## クローラーの起点を定める

まず、クローラの起点となるページはこちら http://npb.jp/games/2018/schedule_10_detail.html 

このカレンダーの試合結果は詳細ページのリンクとなっているので、各月のリンクと詳細ページのリンクを辿ってサイトを巡回する方向性を定めます。

## ページのソースをよ〜く確認する

まずリンクの可否を決めるパターンマッチでは href 属性の値でパターンマッチを行うので、絶対パスか相対パスか、どういった書式・ルールなのか？をhrefの文字列からパターンを考えておく必要があります。

また、各リンク先のページからデータを抜き出す際は CSS セレクタかXPathでデータを拾ってくる必要があります。どのような構造になっているのかブラウザの開発ツールなどでパスを確認しておきましょう。

## サンプルのプロジェクトを clone する。

それでは早速ターミナルなどから適当な作業フォルダに移動し、https://github.com/scrapy/booksbot.git のリポジトリを clone してきます。

`git clone https://github.com/scrapy/booksbot.git`

## とりあえず実行

このサンプルは http://books.toscrape.com というサンプル用のサイトをクローリングするクローラーです。以下のコマンドでクローラーを起動します。
```
cd booksbot
scrapy crawl books
```
scrapy 第3引数のbooks は"spider"というscrapyの上で動く"ボット"のクラス名となります。

scrapinghub上で動かすためにはこのような設定が必要なものがいくつか必要となります。

## コードの構造

scrapy は下記のような最低限のファイル構成が必要です。

```
./scrapy.cfg  <-- scrapy が起動するためのブートストラップ設定ファイル
 |-books       <-- 実際のクローラー用パッケージフォルダ
    |- __init__.py   <-- "パッケージ"をあらわすpythonのおまじないファイル
    |- settings.py   <-- クローラの設定ファイル
    |- spiders       <-- ボット本体コード用パッケージフォルダ
        |- __init__.py  <-- "パッケージ"をあらわすpythonのおまじないファイル
        |- books.py     <-- ボット本体クラス
```

上記のscrapy.cfgのファイル名は固定です。spidersフォルダは慣用的に決まっているのでほぼ固定、"books"はリネームしてOKです。
ただし、各設定ファイルとの整合性は必要です。

## ボット本体クラスの構造

scrapy のボットは基本的にはシンプルな構造です。
```
import scrapy

class BooksSpider(scrapy.Spider):
    name = "books"
    allowed_domains = ["books.toscrape.com"]
    start_urls = [
        'http://books.toscrape.com/',
    ]

    def parse(self, response):
        for book_url in response.css("article.product_pod > h3 > a ::attr(href)").extract():
            yield scrapy.Request(response.urljoin(book_url), callback=self.parse_book_page)
        next_page = response.css("li.next > a ::attr(href)").extract_first()
        if next_page:
            yield scrapy.Request(response.urljoin(next_page), callback=self.parse)

    def parse_book_page(self, response):
        item = {}
        product = response.css("div.product_main")
        item["title"] = product.css("h1 ::text").extract_first()
        item['category'] = response.xpath(
            "//ul[@class='breadcrumb']/li[@class='active']/preceding-sibling::li[1]/a/text()"
        ).extract_first()
        item['description'] = response.xpath(
            "//div[@id='product_description']/following-sibling::p/text()"
        ).extract_first()
        item['price'] = response.css('p.price_color ::text').extract_first()
        yield item
```

scrapy.Spiderクラスを継承し、ボット名や起点となるURL、ドメインなどを設定します。

### リンクを辿る

parse関数ではリンクを辿る際のHTMLパースのルールを記述します。

単にリンクを辿るだけの場合は、scrapy.Request の callbackに自分自身であるseld.parseを指定してyieldで返却します。

リンク先がデータ抽出対象の場合は、scrapy.Request の callbackにself.parse_book_page関数を指定してyieldで返却します。

### データの抽出

scrapy.Requestオブジェクトでコールバックに指定されているのでこの関数が呼ばれていますが、命名規則はありません。

ここでは実際にページからデータを抽出する処理を記述します。

XPathやCSSセレクタを指定してタグを特定し、値をハッシュに入れています。

ハッシュのキーは任意です。

## scrapy の APIリファレス

scrapy の APIリファレンスは以下のサイトです。今回は基本的な使い方だけですがscrapyは非常に高機能なクローラーです。

データの抽出や加工に困ったらこちらをすぐに参照しましょう！

https://doc.scrapy.org/en/latest/index.html

## プロ野球の試合をクローリングするように改造

scrapy の APIを駆使し、改造したコードは以下のようになります。

```
from __future__ import absolute_import

from scrapy import Request
from scrapy.linkextractors import LinkExtractor
from scrapy.loader import ItemLoader
from scrapy.loader.processors import Identity
from scrapy.spiders import Rule

from ..utils.spiders import BasePortiaSpider
from ..utils.starturls import FeedGenerator, FragmentGenerator
from ..utils.processors import Item, Field, Text, Number, Price, Date, Url, Image, Regex
from ..items import PortiaItem


class NpbJp(BasePortiaSpider):
    name = "npb.jp"
    allowed_domains = [u'npb.jp']
    start_urls = [u'http://npb.jp/games/2018/schedule_03_detail.html']
    rules = [
        Rule(
            LinkExtractor(
                allow=(
                    u'/scores/2018/\\d+/\\w\\-\\w\\-\\d\\d/',
                    u'.*/schedule_\\d+_detail.html'),
                deny=()),
            callback='parse_item',
            follow=True)]
    items = [
        [
            Item(
                PortiaItem,
                None,
                u'#game_stats',
                [
                    Field(
                        u'GameDay',
                        '.game_tit > time *::text',
                        [],
                        True),
                    Field(
                        u'VisitorTeam',
                        '.line-score > div > table > .top > th > .flag_t_2018 *::text, .line-score > div > table > tbody > .top > th > .flag_t_2018 *::text',
                        []),
                    Field(
                        u'VisitorScore',
                        '.line-score > div > table > .top > .total-1 *::text, .line-score > div > table > tbody > .top > .total-1 *::text',
                        []),
                    Field(
                        u'HomeTeam',
                        '.line-score > div > table > .bottom > th > .flag_g_2018 *::text, .line-score > div > table > tbody > .bottom > th > .flag_g_2018 *::text',
                        []),
                    Field(
                        u'HomeScore',
                        '.line-score > div > table > .bottom > .total-1 *::text, .line-score > div > table > tbody > .bottom > .total-1 *::text',
                        [])])]]
```

実際に動くコードは以下のリポジトリになります。

https://github.com/yoshinori-koide/npb2018

## Mac OS X の要注意点

Macでは「¥」キーで"¥"が打てますが、Pythonではバックスラッシュと"¥"は違います‼️

Python の正規表現で使用するエスケープのバックスラッシュはこちらの"\\"です。 alt+¥でバックスラッシュが打てますので覚えてください。

alt + ¥で"\\"です！！！！