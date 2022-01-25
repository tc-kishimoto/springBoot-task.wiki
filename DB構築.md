* 本システムで使用するデータベース、テーブルを記載します。  
  ※DB連携の単元末課題と同じデータベースやテーブルのため、既に作成済みの場合は作成する必要はありません。  
  ※必要なSQL文は配布資料の「DB構築.sql」ファイルにあります。  

## データベース
<table>
  <tr>
    <th>DB名</th>
    <td>axizdb_task</td>
  </tr>
  <tr>
    <th>ユーザー名</th>
    <td>axizuser</td>
  </tr>
  <tr>
    <th>ユーザーパスワード</th>
    <td>axiz</td>
  </tr>
</table>

## テーブル(初期値を合わせて表示)
### roleテーブル
<table>
  <tr>
    <th>role_id</th>
    <th>role_name</th>
  </tr>
  <tr>
    <th>INT</th>
    <th>VARCHAR(50)</th>
  </tr>
</table>
※role_idをPRIMARY KEYとする。

### user_infoテーブル
<table>
  <tr>
    <th>user_id></th>
    <th>login_id</th>
    <th>user_name</th>
    <th>telephone</th>
    <th>password</th>
    <th>role_id</th>
  </tr>
  <tr>
    <th>SERIAL</th>
    <th>VARCHAR(50)</th>
    <th>VARCHAR(50)</th>
    <th>VARCHAR(50)</th>
    <th>VARCHAR(50)</th>
    <th>INT</th>
  </tr>
  <tr>
    <td>101</td>
    <td>sato</td>
    <td>佐藤</td>
    <td>09011111111</td>
    <td>axiz</td>
    <td>1</td>
  </tr>
  <tr>
    <td>102</td>
    <td>suzuki</td>
    <td>鈴木</td>
    <td>09022222222</td>
    <td>bxiz</td>
    <td>1</td>
  </tr>
  <tr>
    <td>103</td>
    <td>takahashi</td>
    <td>高橋</td>
    <td>09033333333</td>
    <td>cxiz</td>
    <td>1</td>
  </tr>
  <tr>
    <td>104</td>
    <td>tanaka</td>
    <td>田中</td>
    <td>09044444444</td>
    <td>dxiz</td>
    <td>2</td>
  </tr>
  <tr>
    <td>105</td>
    <td>ito</td>
    <td>伊藤</td>
    <td>09055555555</td>
    <td>exiz</td>
    <td>2</td>
  </tr>
  <tr>
    <td>106</td>
    <td>yamamoto</td>
    <td>山本</td>
    <td>09066666666</td>
    <td>fxiz</td>
    <td>2</td>
  </tr>
  <tr>
    <td>107</td>
    <td>watanabe</td>
    <td>渡辺</td>
    <td>090777777777</td>
    <td>gxiz</td>
    <td>2</td>
  </tr>
  <tr>
    <td>108</td>
    <td>nakamura</td>
    <td>中村</td>
    <td>09088888888</td>
    <td>hxiz</td>
    <td>2</td>
  </tr>
  <tr>
    <td>109</td>
    <td>kobayashi</td>
    <td>小林</td>
    <td>09099999999</td>
    <td>ixiz</td>
    <td>2</td>
  </tr>
  <tr>
    <td>110</td>
    <td>kato</td>
    <td>加藤</td>
    <td>09000000000</td>
    <td>jxiz</td>
    <td>2</td>
  </tr>
</table>
※user_idについて
  * 内部管理用のキー。レコードの登録時に自動で採番する。画面に表示することはなく、変更も不可。
  * PRIMARY KEYとする。
  * 初期値は101とする。
※login_idについて  
  * ログイン時に使用するID。login_idとpasswordでログインするため、login_idは一意とする。  
  * login_idには、UNIQUE制約を設定する。

## チャレンジ課題用
### user_infoテーブル
<table>
  <tr>
    <th>usr_id</th>
    <th>login_id</th>
    <th>user_name</th>
    <th>telephone</th>
    <th>password</th>
    <th>role_id</th>
    <th>create_datetime</th>
    <th>update_datetime</th>
  </tr>
  <tr>
    <th>SERIAL</th>
    <th>VARCHAR(50)</th>
    <th>VARCHAR(50)</th>
    <th>VARCHAR(50)</th>
    <th>VARCHAR(50)</th>
    <th>INT</th>
    <th>TIMESTAMP</th>
    <th>TIMESTAMP</th>
  </tr>
</table>
* user_infoテーブルに、登録日時・更新日時を持たせるため、下記カラムを追加する。  
  * create_datetime  登録日時(日付＋時刻)として使用。NULL許容。
  * update_datetime  更新日時(日付＋時刻)として使用。NULL許容。