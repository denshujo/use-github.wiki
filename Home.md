# [[政府の職員が GitHub を活用する]]ことを勇気づける

## 問題意識とその分析
政府の職員が GitHub を活用することについて、**必要な[[プラクティス]]を組織の中で再現できるものにする**ことについて考えたいと思っています。

**必要なプラクティス**というのは、確かに政府の業務のために必要であって、なおかつ具体的な[[実践]]について考えたいということを意味していると分析します。

**組織の中で再現する**というのは、単なる「[[スーパー公務員]]」の孤独な行動ではなく、「[[ふつうの公務員]]」が業務指示を受けて、[[引き継ぎ可能]]な形で実践をしていき、しかもその[[実践]]が部署を超えて再現可能である様を意味していると分析しています。

## 狙い
@hfu が[[政府の職員が GitHub を活用する]]ことについて**必要なプラクティスを組織の中で再現できるものにする**ことを考えている主な狙いは割と技術的で、次のようなものです。

- 政府側がなるべく [[raw data]] に近いものを GitHub に出し、それを使った[[サービス]]は誰でも作れる形をまず確保する。
- その上で、政府側も[[サービス]]をこれまで通り作るが、[[raw data]] が[[スタティック]]に出ていることを前提にするので、[[サービス]]が割と [[Jamstack]] っぽくなる。
- その結果、[[OS]]、[[ミドルウェア]]、[[ランタイム]]、ライブラリ等に対する政府アプリケーションへの依存度が低下し、政府側アプリケーションの[[運用費]]が圧縮される。
- もちろん、[[Open Collaboration]] も充実する。究極系としては、政府側が独自のアプリケーションを開発する必要はなくなり、[[raw data]] の更新や顧客視点の活用推進にリソースを重点的に割り当てることができるようになる。
- [[技術的負債]]を抱えて[[2025年の崖]]にまっしぐらということになることを回避するために、[[Jamstack]]　気味に舵を切りたい。
- でも、[[ふつうの公務員]]は「FTP サイトにデータを公開しただけ」的な運用には耐えられないので、GitHub を使って「[[スタティック]]な [[raw data]] を高速に回すアジャイルなループ」を実現した。

もう少し[[ビッグピクチャー]]気味に言うと、**[[縦割り]]のシステムを[[横割り]]にして[[業務効率化]]する**ということだと思っています。[[スタティック]]な[[raw data]]と、[[クラウドバイデフォルト]]の流れを活用した[[クラウド技術]]のネイティブな活用、それによる[[運用費]]の圧縮、という[[ビッグピクチャー]]の中で、データの[[プッシュ]]側を[[制約で解放する]]手法が[[政府の職員が GitHub を活用する]]です。

→ [[縦割りのシステムを横割りにする]]

## 吟味すべきコンセプト
- [ ] 浸かってみることで、よく分かる

## 日本の政府内での実践例
### 政府相互運用性フレームワーク(GIF)
[政府相互運用性フレームワーク（GIF）](https://www.digital.go.jp/policies/data_strategy_government_interoperability_framework/) は Github で公開されています。

ただし、[[オペレーション]]は GitHub ネイティブではありません。[[オペレーション]]については、[リポジトリ](https://github.com/JDA-DM/GIF)で次のように説明されています。
>現在、当該GitHubでのご意見やご質問(Issues)、資材変更(Pull Request)などの受付は行なっておりません。 お問い合わせについては、専用のフォームやメールをご利用ください。

### 東京都デジタルツイン実現プロジェクト
https://github.com/tokyo-digitaltwin

### 地理院地図
[gsimaps (地理院地図)](https://github.com/gsi-cyberjapan/gsimaps)は 2022年10月時点で 1300 コミットを重ねています。
プルリクエストをマージできた例もありますが、他方で、「いただいたご提案は今後の参考とさせていただきます。」という対応でクローズしているプルリクエストも多数あります。

## 米国の政府内での実践例
### [[Federalist]]
GitHub と[[オブジェクトストレージ]]で[[スタティック]]にサイトをホストする方法のようです。
- https://cloud.gov/pages/
- https://github.com/cloud-gov/pages-core

## 動画
- [Alvand Salehi: The People's Code - GitHub Universe 2016](https://www.youtube.com/watch?v=z_4B9oVGa3k) - "This is your code. This is our code. This is the people's code."
- [CfA Summit 2013 | What Github Teaches Us About Government | Ben Balter](https://www.youtube.com/watch?v=Owq6K79ZBy8)

## References
次の記事や文献からポジティブな影響を受けています。ありがとう。また、これらの記事や文献に触れるきっかけを提供してくれた全ての皆様に感謝します。

- [Mistry et al.: Analyzing Government Use of GitHub for Collaboration: An Empirical Approach to Measuring Open Government and Open Collaboration](https://uwspace.uwaterloo.ca/bitstream/handle/10012/15666/Mistry_Jaydeep.pdf) aliased [[Mistry論文]]
- [関 治之 × 市谷聡啓 ～組織を芯からアジャイルにする対談～ 後編 ＠シン・アジャイルコミュニティ](https://redjourney.jp/reading/articles/2022/10/12/shinagile-taidan0816-2/) aliased [[関市谷対談]]
- [Ben Balter: Five best practices in open source: internal collaboration](https://ben.balter.com/2015/03/08/open-source-best-practices-internal-collaboration/)
- [GitHub and Government](https://government.github.com/)
- [Ben Balter: Five best practices in open source: external engagement](https://ben.balter.com/2015/03/17/open-source-best-practices-external-engagement/)

## [[ChangeLog]]