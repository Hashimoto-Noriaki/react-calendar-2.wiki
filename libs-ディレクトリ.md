### src/libs（または src/lib）ディレクトリ
***アプリケーションで共通して使う関数やモジュールをまとめるためのディレクトリ***

### libsに配置するもの
***アプリケーション全体で共通して使うロジックやユーティリティ関数をlibsにまとめます。***

|用途|具体的なファイル例|
|---|----|
|日付操作関連||
|API リクエスト|dateUtils.ts（formatDate(), isWeekend() など）|
|データ変換|apiClient.ts（fetchData(), postData() など）|
|バリデーション|formatter.ts（convertToCurrency(), formatPhoneNumber() など）|
|カスタムフック|useAuth.ts, useFetch.ts など|
|定数|constants.ts（API_ENDPOINTS, ROUTES など）|

