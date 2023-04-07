在`0.b.5.3`版本中，引入了`config.ini`作为全局的配置项，可以支持用户自定义一些功能和表现。

首先更新到`0.b.5.3`及以后的版本，并将`config_example.ini`更名/复制为`config.ini`！

> __Notice!__
>
> 部分配置项只是写在这里，还没有代码去执行对应的操作，注释开头带 * 的表示未实现的。
>
> 本页最后记录了个版本config.ini的更新记录，遇到config报错时可以查看一下。
> 

## 全局配置

全局配置在common组中，具体包含下面这些：

```ini
[common]
# 轮询间隔，单位秒，不建议低于5s
poll_time = 15
# 轮询直播的间隔次数，直播的轮询延迟为poll_time x pool_live
pool_live = 5
# 日志保存时间，与Hoshino独立，日志目录为  ./log/
log_max_days = 7
# 日志等级，支持trace, debug, info, warn, error
log_level = debug
# 如果动态发布到现在的时间差长于这个，认为是旧动态并忽略。单位：分钟
available_time = 30
# *只推送视频内容
only_video = false
# *只推送动态内容, only_video=ture 时本配置无效
only_dynamic = false
# *是否推送转发内容，上面两个任意为true时本配置无效
repost = true
# *是否推送直播开播，默认为开
share_live = true
# 全局屏蔽词，如果想看广告的话这里留空
global_black_words = 拼多多,恰饭,课程,免费领取
# 默认是否显示转发的抽奖动态，true或false。该选项可以使用指令为up单独配置。
# （含转发他人的抽奖、发布抽奖结果）
sharelucky = false
# 是否检查更新，如果有更新也只会输出在日志中
 # 0=不更新，1=从gitee检查更新(国内推荐)，2=从github检查更新
if_check_update = 1
# 启用使用短昵称猜测用户的功能。支持关注、取关。
guess_who = true
```

## 图片缓存配置

为了防止时间久了图片文件占用太多空间，每天凌晨00:00会进行图片缓存清理，清理的对象为动态发布的图片和各种封面。头像、表情包、粉丝装扮等不纳入清理范围。

此外这里还可以配置是否将插件生成的图片进行保存，以及清理周期。

```ini
[cache]
# 素材图片缓存时间（包括图文动态、视频封面、专栏封面等。）0=不删除
image_cache_days = 7
# *是否缓存生成的动态卡片，命名方式： uid_nickname_dyid_type_oritype.png
dycard_cache = false
# *动态卡片缓存时间，0=不删除
dycard_cache_days = 7
```

## 控制权限配置

对于机器人权限进行的配置，该配置只对`bili-notice-hoshino`生效，如果移植到其他机器人或平台，该配置不会被加载。

这里的配置项都支持`admin`、`group、`all`选项，如果是其他内容，都会重定向至`admin`。具体来说，`admin`指代机器人管理员，`group`包括机器人管理员+群主+群管理。推荐关注取关功能支持到`group`即可。`all`表示任何人都具有管理权限，不建议使用。

```ini
[authority]
# 关注和取关指令的执行权限
# admin = 只有机器人管理员可以, group = 只有admin+群主+群管理, all = 所有人都可以
follow = group
# 机器人控制指令，注意指令是全局生效的，建议只使用admin。
cmd = admin
```

## 卡片绘制配置

在插件绘制动态卡片时，这里的项目有助于调整卡片的最终呈现效果。不过这里也是未实现项目最多的地方。

```ini
[drawCard]
# *卡片风格，支持web和app
style = web
# 动态卡片宽度，默认680px
width = 680 
# *动态卡片最大长度，默认1200px
height_max = 1200
# *元素缩放倍率，以680为基础。过小可能比例不协调，过大可能元素超出图片。
box_size_agnification = 1.0
# *图片的限制尺寸，单位px，作为长边
# 所有单图图片都会被尝试缩放到这个范围内。
# 其中image_min_size 是多图时，裁切出的正方形图片的大小
image_max_size = 320
image_min_size = 104 
# 单图时，图片的最大比例，纵图和横图共享，默认3:4，比如16:9可以显示大多数手机的截屏图片。
image_ratio = 3:4
# 以下三个是字体尺寸
# 大字体，用户昵称，单位px
font_size_1 = 18
# 中字体，动态正文、视频(等)标题、转发页的昵称，单位px
font_size_2 = 14
# 小字体，三连信息、视频(等)简介、视频(等)播放和弹幕信息，单位px
font_size_3 = 12
# *是否显示用户的头像框
need_avatar = true
# *是否显示用户的卡片背景（粉丝装扮）
need_fan_bg = true
```

## 已启用的配置项

```ini
[common]
poll_time = 15
log_max_days = 7
log_level = debug
available_time = 30
only_video = false
only_dynamic = false
repost = true
global_black_words = 拼多多,恰饭,课程,免费领取
sharelucky = false
if_check_update = 1

[cache]
image_cache_days = 7
dycard_cache = false
dycard_cache_days = 7

[authority]
follow = group
cmd = admin

[drawCard]
width = 680 
font_size_1 = 18
font_size_2 = 14
font_size_3 = 12
```

## 配置项更新记录

从`0.b.5.3`之后的版本开始，所有新增配置项或者配置项的启用/失效都会在这里记录，方便用户调整。

> *0.b.5.4*  |  添加[commin.guess_who]项目，版本更新后投入使用。
