# Welcome to the ToonLib2 wiki!!

ToonLib2へようこそ。ここではJavaのGraphicsやJFrameを簡単に扱い、動作させるゲームエンジンを作成しました。
## 由来
これはもともとCodeToonというゲームを作成した際の副産物でした。
CodeToonとは二人のプレイヤーがプログラミングを行い、互いのPCをハッキングしあう対戦ゲームです。
CodeToonでパッケージ化していたGraphicsを管理するアルゴリズムがかなり使いやすかったことから、ほかのゲームでも応用できると考えました。
そこで誕生したのがToonLibです。

## 基本的な使い方
LunchSceneクラスを定義することでJFame,スレッド管理などがすべて自動でインスタンスされます。
`LunchScene exsample = new LunchScene(String title, boolean isFull)`

Sceneを定義するには`IbaseScene`というインターフェイスを継承してください。