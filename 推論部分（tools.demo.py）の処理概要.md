## 概要
```
処理概要を読み解くに当たって、まず推論部分から把握してネットワーク構造を
把握するのが良いと思われた。
そのため、./tools/demo.pyをリバースエンジニアリングして、処理の流れを
把握した。把握できた内容を以下にまとめる。
```

## 処理概要
```
main(model_path)
  get_network(args.demo_net) #モデルの読み込み
    networks.factory.get_network
      networks.VGGnet_train()
  demo(sess, net, im_name)
    im_detect(sess, net, im)  #候補領域の抽出
    vis_detections(im, cls, dets, ax, thresh=CONF_THRESH)  #可視化
```

## ネットワーク構造
```
VGG16   #block5_conv3 (Convolution2D)     (None, 14, 14, 512) 
-> proposal_layer
-> fully_connection  #box: (300, n_class*4)  confidence: (300, n_class)
```

## 処理パフォーマンス
```
ローカルのmacbookのCPU環境では11~12sほどだった。
https://soralab.space-ichikawa.com/2016/09/py-faster-rcnn-demo/
上記記事の、GTX 960では0.3秒で動いたらしい。（VGG16部分をZFモデルに変えると0.1秒）

GPU環境では悪くない、反面Raspberry Piなどのロースペックマシンで動かす際には若干
厳しそう。そのため、
・ロースペックのマシンで実行しなくてはならない
・特定の問題だけ解ければ良いので、データセットの与え方が工夫できる
場合においては、畳み込み部分を工夫するか、OpenCVなどである程度ヒューリスティックに
解くかなどの選択肢などもあるのではないかと思われる。
```