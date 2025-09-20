「index.html」がゲーム画面を表示するもので、それ以外のフォルダが様々な処理を行うためのデータとなっています。

このWebGL用に出力されたファイルをサーバーに公開することで、他の人たちもブラウザ上でゲームを遊べるようになるのです。

ただし、「index.html」をエクスプローラーから開こうとすると、Chrome等のブラウザで下記のようなエラーが出ます。

Failed to download file Build/Sample_WebGL.data.gz. Loading web pages via a file:// URL without a web server is not supported by this browser. Please use a local development web server to host Unity content, or use the Unity Build and Run option.

簡潔に言うと、「このブラウザではこのファイルを開けませんよ」と言われています。

Mozilla Firefoxなどから開けるようなので、ローカルから開く場合はそちらを利用してください
