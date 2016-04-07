#获取API认证的apiKey和secretKey#
API认证具体申请位置：设置->账户->API，点击"创建Token"即可获得，其中apiKey是Haobtc提供给API用户的访问密钥，secretKey用于对请求参数签名的私钥。 注意： 请勿向任何人泄露这两个参数，这两个参数关乎账号安全。

#生成待签名字符串#
用户提交的参数除sign外，都要参与签名。待签名字符串要求按照参数名进行排序（首先比较所有参数名的第一个字母，按abcd顺序排列，若遇到相同首字母,则看第二个字母, 以此类推。）
例如：对于如下的参数进行签名 string[] parameters={"api_key=a06f5c1a-4ee8-45cd-ac3d-06dfdb27ec12"，"symbol=btc_usd","type=buy","price=680","amount=1.0"}; 生成待签名字符串为：amount=1.0&api_key=a06f5c1a-4ee8-45cd-ac3d-06dfdb27ec12&price=680&symbol=btc_usd&type=buy

#MD5签名#
在MD5签名时,需要私钥secretKey参与签名。将待签名字符串添加私钥参数生成最终待签名字符串，例如：amount=1.0&api_key=a06f5c1a-4ee8-45cd-ac3d-06dfdb27ec12&price=680&symbol=btc_usd&type=buy&secret_key=secretKey 注意“&secret_key=secretKey” 为签名必传参数。利用32位MD5算法 对最终待签名字符串进行签名运算,从而得到签名结果字符串(该字符串赋值于参数 sign)，MD5计算结果中字母全部大写。