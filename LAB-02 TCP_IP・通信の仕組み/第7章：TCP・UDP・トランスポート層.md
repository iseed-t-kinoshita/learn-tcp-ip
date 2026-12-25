
LAB-02-07｜3時間｜BOOK-01 第6章

**LAB-02の中で最も重要な章です。** ポートスキャン、サービス調査、ファイアウォール、DoS、セッションハイジャックなどの学習につながります。

### **7.1 TCPとUDPの違い**

|項目|TCP|UDP|
|---|---|---|
|接続方式|コネクション型|コネクションレス型|
|到達確認|あり|なし|
|再送制御|あり|なし|
|順序保証|あり|なし|
|フロー制御|あり|なし|
|輻輳制御|あり|UDP自体にはなし|
|ヘッダーサイズ|最小20バイト|8バイト|
|主な用途|HTTP/1.1・SSH・SMTP|DNS・DHCP・音声通信等|

### **7.2 学習項目**

|学習項目|習得すべき知識|
|---|---|
|Port Number|アプリケーション間の通信識別|
|Source Port|送信元ポート番号|
|Destination Port|宛先ポート番号|
|Socket|通信のためのインターフェース・通信端点|
|5-tuple|通信フローを識別する5つの情報|
|Well-known Port|0〜1023番|
|Registered Port|1024〜49151番|
|Dynamic Port|49152〜65535番|
|Sequence Number|データの順序を管理する番号|
|Acknowledgment Number|次に受信を期待する位置|
|Window Size|受信可能なデータ量に関する情報|
|MSS|TCPセグメントの最大データサイズ|
|Retransmission|データの再送|
|Flow Control|フロー制御|
|Congestion Control|輻輳制御|
|3-way Handshake|TCP接続確立|
|Connection Termination|TCP接続切断|
|TCP State|TCP接続の状態管理|
|SCTP|メッセージ指向のトランスポートプロトコル|
|QUIC|UDP上で信頼性・暗号化等を提供する通信プロトコル|

### **7.3 TCPフラグ**

|フラグ|正式名称|役割|
|---|---|---|
|SYN|Synchronize|接続確立・シーケンス番号の同期|
|ACK|Acknowledgment|確認応答番号が有効であることを示す|
|FIN|Finish|接続終了|
|RST|Reset|接続のリセット|
|PSH|Push|データの速やかな引き渡しを促す|
|URG|Urgent|緊急ポインタが有効であることを示す|
|ECE|ECN-Echo|輻輳通知|
|CWR|Congestion Window Reduced|輻輳通知への応答|

### **7.4 TCP接続確立・切断の仕組み**

接続確立接続切断

3ウェイハンドシェイクによる接続確立。シーケンス番号は説明用の例です。

### **7.5 TCP接続状態**

|状態|意味|
|---|---|
|LISTEN|接続要求の待受中|
|SYN_SENT|SYN送信後|
|SYN_RECEIVED|SYN受信・SYN/ACK送信後|
|ESTABLISHED|接続確立済み|
|FIN_WAIT_1|FIN送信後、確認応答等を待機|
|FIN_WAIT_2|相手側の接続終了を待機|
|CLOSE_WAIT|相手からFINを受信し、アプリケーションの終了処理を待機|
|CLOSING|双方がほぼ同時に接続終了を要求|
|LAST_ACK|最終ACKを待機|
|TIME_WAIT|遅延パケット等を考慮した待機|
|CLOSED|接続なし|

### **7.6 セキュリティとの関連**

|攻撃・診断手法|理解すべき概要|
|---|---|
|TCP Connect Scan|TCP接続によるポート状態の確認|
|SYN Scan|SYNに対する応答を利用したポート調査|
|FIN Scan|FINに対する応答を利用した調査|
|UDP Scan|UDP通信によるポート状態の調査|
|SYN Flood|未完了の接続要求によるリソース消費|
|TCP Session Hijacking|TCP通信セッションに関する攻撃|
|Port Filtering|通信の許可・拒否による到達性の制御|

詳細な実習は後続のLAB-10、LAB-17、LAB-18で扱います。

### **7.7 クリア条件**

- TCPとUDPの違いを説明できる。
    
- 3ウェイハンドシェイクを図に描ける。
    
- TCPの主要なフラグを説明できる。
    
- Sequence NumberとAcknowledgment Numberを説明できる。
    
- TCP接続状態の主要項目を説明できる。
    
- ポート番号とソケットの違いを説明できる。
    
- 送信元ポートと宛先ポートの役割を説明できる。
    
- TCPの再送制御・フロー制御・輻輳制御を区別できる。
    
- SYN Floodが成立する理由を説明できる。
    
- ポートが開いているとはどういう状態なのか説明できる。
    

**技術演習：第10章で実施する。**