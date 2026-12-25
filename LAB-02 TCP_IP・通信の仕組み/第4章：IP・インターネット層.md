
LAB-02-04｜2時間｜BOOK-01 第4章・第5章

### **4.1 学習項目**

|学習項目|習得すべき知識|
|---|---|
|Internet Protocol|ネットワーク間でパケットを配送する仕組み|
|IPv4|32ビットのIPアドレス|
|IPv6|128ビットのIPアドレス|
|IP Header|IPパケットの制御情報|
|Source IP Address|送信元IPアドレス|
|Destination IP Address|宛先IPアドレス|
|TTL|パケットの生存範囲を制限する値|
|Hop Limit|IPv6における中継回数の制限|
|Protocol Number|上位プロトコルの識別番号|
|IP Fragmentation|IPパケットの分割|
|DF・MF|IPv4フラグメンテーション関連フラグ|
|Fragment Offset|分割されたデータの位置|
|Header Checksum|IPv4ヘッダーの誤り検出|
|ICMP|IP通信に関する制御・エラー通知|
|ICMPv6|IPv6における制御メッセージ|
|NDP|IPv6の近隣探索|
|Loopback|自分自身への通信|
|Link-local|ローカルリンク内で使用するアドレス|

### **4.2 IPv4ヘッダーの構造**

IPv4ヘッダーは通常20バイト。オプションがある場合は最大60バイト。

### **4.3 主要なIPプロトコル番号**

|プロトコル番号|プロトコル|
|---|---|
|1|ICMP|
|2|IGMP|
|6|TCP|
|17|UDP|
|41|IPv6 encapsulation|
|47|GRE|
|50|ESP|
|51|AH|
|58|ICMPv6|
|89|OSPF|

ポート番号とIPプロトコル番号は異なるものなので、混同しないようにしてください。

### **4.4 ICMPの主要なメッセージ**

|Type（IPv4）|名称|用途|
|---|---|---|
|0|Echo Reply|pingへの応答|
|3|Destination Unreachable|宛先到達不能|
|5|Redirect|経路変更通知|
|8|Echo Request|pingによる問い合わせ|
|11|Time Exceeded|TTL超過などの通知|

### **4.5 クリア条件**

- IPv4とIPv6の違いを説明できる。
    
- IPv4ヘッダーの主要項目を説明できる。
    
- TTLの役割を説明できる。
    
- IPフラグメンテーションの仕組みを説明できる。
    
- プロトコル番号とポート番号の違いを説明できる。
    
- ICMPの役割を説明できる。
    
- pingとtracerouteの仕組みを説明できる。
    
- ICMPにTCP・UDPのようなポート番号がない理由を説明できる。
    

### **4.6 技術演習**

```
ping -c 4 127.0.0.1
```

**課題：** pingの実行結果から、送受信パケット数、パケットロス率、往復時間（RTT）、TTLを確認し、それぞれの意味を説明してください。