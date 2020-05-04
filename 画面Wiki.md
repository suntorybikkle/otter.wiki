## コーディングについて
Vue-Routerは使用するが、Vuexは使用しない。  

### フォルダ構成
* src/components　再利用可能のコンポーネントを記述  
* src/views　ブラウザに表示するものを記述（Home, Login, Record）  
* src/graphs　Recordで表示するグラフのみ

分類不可能、再利用を行わないものはsrc/viewsに直接記述してしまう。  

CSSは基本的にSCSSで記述。命名規則はBEMにのっとる。  

## 参考
* ディレクトリ構成
https://tech.smartcamp.co.jp/entry/2019/08/29/115331
* グラフ
https://apexcharts.com/