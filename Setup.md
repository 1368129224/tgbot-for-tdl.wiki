0. install and make sure `tdl` is executable in the shell
1. download release or clone git
2. install requirements `pip install -r requirements.txt`
3. run `app.py` to generate defalut config `python app.py`
4. Modify the configuration file
```
# *** TDL telegram bot ***
# TDL: https://github.com/iyear/tdl

debug = "False"
enable_ipv6 = "False"
bot_token = "123456789:abcdefghijk"
download_path = "/path/to/save/download/media"
proxy_url = "httpx://USERNAME:PASSWORD@PROXY_HOST:PROXY_PORT"

# To use socks proxy, need to install extra python package:
# pip install python-telegram-bot[socks]
# and set socks proxy:
# proxy_url = "socks5://user:pass@host:port"

tags = ["dog", "cat"]
```
5. run app `python app.py`
6. send message link to your bot
```
https://t.me/telegram/193
https://t.me/c/1697797156/151
https://t.me/iFreeKnow/45662/55005
https://t.me/c/1492447836/251015/251021
https://t.me/opencfdchannel/4434?comment=360409
https://t.me/myhostloc/1485524?thread=1485523
...
```
7. select tag
8. check the download path
9. enjoy~