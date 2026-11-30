# 豆瓣电影 TOP250 数据爬取

> 用 Python 爬取豆瓣电影 TOP250 榜单：250 部电影、9 个字段，一键导出 CSV。

> *A Python scraper for Douban Movie Top 250 — 250 movies × 9 fields, exported to CSV.*

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Stars](https://img.shields.io/github/stars/mashukui/douban_movie_top250?style=social)](https://github.com/mashukui/douban_movie_top250/stargazers)

如果这个项目对你有帮助，欢迎点个 ⭐️ **Star** 支持一下，这是我持续更新的动力。

## 目录

- [项目简介](#项目简介)
- [视频讲解](#视频讲解)
- [快速开始](#快速开始)
- [数据说明](#数据说明)
- [项目结构](#项目结构)
- [核心代码讲解](#核心代码讲解)
- [免责声明](#免责声明)
- [更新记录](#更新记录)
- [作者](#作者)

## 项目简介

前几天，我分享过一个 Python 爬虫案例，爬取**豆瓣读书 TOP250** 数据：[【python爬虫案例】用 python 爬豆瓣读书 TOP250 排行榜！](https://www.cnblogs.com/mashukui/p/17514196.html)

今天，再分享一期：**用 Python 爬取豆瓣电影 TOP250 数据**。爬虫大体流程和豆瓣读书类似，细节之处见逻辑。

爬取对象：<https://movie.douban.com/top250>

![豆瓣电影TOP250页面](static/screenshot-douban-top250.png)

## 视频讲解

本人录制的代码讲解视频，不想看代码的话可以直接跟着视频走：

[![点击封面观看完整讲解视频](static/cover.png)](https://www.bilibili.com/video/BV1Fq4y117JB/)

> 📺 **B 站观看**：<https://www.bilibili.com/video/BV1Fq4y117JB/>（UP 主：[@马哥python说](https://space.bilibili.com/438486155)）

## 快速开始

**环境要求**：Python 3.8 及以上

安装依赖：

```bash
pip install -r requirements.txt
```

运行爬虫：

```bash
python DoubanMovie250.py
```

运行期间终端会打印每一页的抓取进度，**共 10 页 × 每页 25 条 = 250 条**，页间隔 2 秒（防反爬），全程约 20~30 秒。

运行结束后，当前目录下会生成 `MovieDouban250.csv`：

![爬取结果数据](static/screenshot-result-csv.png)

## 数据说明

数据采集于 **2023 年 6 月**，为固定快照，不会随豆瓣榜单变化自动更新。

共 **250 条**记录，包含 9 个字段：

| 字段 | 说明 | 示例 |
|---|---|---|
| 电影名称 | 含中外文别名 | 肖申克的救赎 / The Shawshank Redemption |
| 电影链接 | 豆瓣条目详情页 | https://movie.douban.com/subject/1292052/ |
| 电影评分 | 十分制 | 9.7 |
| 评分人数 | 评价人数 | 3229290 |
| 导演 | 导演及外文名 | 导演: 弗兰克·德拉邦特 Frank Darabont |
| 主演 | 主演及外文名 | 主演: 蒂姆·罗宾斯 Tim Robbins /... |
| 上映年份 | 年份 | 1994 |
| 国家 | 制片国家/地区 | 美国 |
| 类型 | 题材类型 | 犯罪 剧情 |

> 📌 **关于 CSV 的两个细节**
>
> - 第一列是 pandas 默认写出的**索引列**（`0, 1, 2...`），表头为空。用 pandas 读回时需要加 `index_col=0`，否则会多出一列 `Unnamed: 0`
> - 文件编码为 **UTF-8 with BOM**，用 Excel 双击打开不会乱码；用 Python 读取时建议指定 `encoding='utf-8-sig'`

## 项目结构

```
.
├── DoubanMovie250.py              # 爬虫主程序
├── MovieDouban250.csv             # 爬取结果（250 行数据）
├── requirements.txt               # 依赖清单
├── static/                        # README 配图
├── LICENSE
└── README.md
```

## 核心代码讲解

完整代码见仓库根目录的 [`DoubanMovie250.py`](./DoubanMovie250.py)，下面只挑核心逻辑讲解。

首先，导入需要用到的库：

```python
import requests  # 发送请求
from bs4 import BeautifulSoup  # 解析网页
import pandas as pd  # 存取csv
from time import sleep  # 等待时间
```

然后，向豆瓣电影网页发送请求：

```python
res = requests.get(url, headers=headers)
```

利用 BeautifulSoup 库解析响应页面：

```python
soup = BeautifulSoup(res.text, 'html.parser')
```

用 BeautifulSoup 的 select 函数（CSS 解析的方法）编写代码逻辑，部分核心代码：

```python
for movie in soup.select('.item'):
    name = movie.select('.hd a')[0].text.replace('\n', '')  # 电影名称
    movie_name.append(name)
    url = movie.select('.hd a')[0]['href']  # 电影链接
    movie_url.append(url)
    star = movie.select('.rating_num')[0].text  # 电影评分
    movie_star.append(star)
    star_people = movie.select('.bd div span')[3].text  # 评分人数
    star_people = star_people.strip().replace('人评价', '')
    movie_star_people.append(star_people)
```

其中，需要说明的是，《大闹天宫》这部电影和其他电影页面排版不同：

![大闹天宫页面](static/screenshot-damnaotiangong.png)

它的上映年份有 3 个（其他电影只有 1 个上映年份），并且以 "/" 分隔，正好和国家、电影类型的分割线冲突，所以这里特殊处理一下：

```python
if name == '大闹天宫 / 大闹天宫 上下集  /  The Monkey King':  # 大闹天宫，特殊处理
    year0 = movie_infos.split('\n')[1].split('/')[0].strip()
    year1 = movie_infos.split('\n')[1].split('/')[1].strip()
    year2 = movie_infos.split('\n')[1].split('/')[2].strip()
    year = year0 + '/' + year1 + '/' + year2
    movie_year.append(year)
    country = movie_infos.split('\n')[1].split('/')[3].strip()
    movie_country.append(country)
    type = movie_infos.split('\n')[1].split('/')[4].strip()
    movie_type.append(type)
```

最后，将爬取到的数据保存到 csv 文件中：

```python
def save_to_csv(csv_name):
    """
    数据保存到csv
    :return: None
    """
    df = pd.DataFrame()  # 初始化一个DataFrame对象
    df['电影名称'] = movie_name
    df['电影链接'] = movie_url
    df['电影评分'] = movie_star
    df['评分人数'] = movie_star_people
    df['导演'] = movie_director
    df['主演'] = movie_actor
    df['上映年份'] = movie_year
    df['国家'] = movie_country
    df['类型'] = movie_type
    df.to_csv(csv_name, encoding='utf_8_sig')  # 将数据保存到csv文件
```

其中，把各个 list 赋值为 DataFrame 的各个列，就把 list 数据转换为了 DataFrame 数据，然后直接 to_csv 保存。

这样，爬取的数据就持久化保存下来了。

## 免责声明

本项目仅用于 **Python 爬虫技术的学习与交流**，请勿用于商业用途。

- 脚本已做基础限速：**每次翻页间隔 2 秒，单次运行仅发起 10 次请求**，请勿把间隔改小或增加抓取页数
- 请遵守目标网站的 `robots` 协议与用户协议，不要绕过任何反爬机制
- 爬取所得数据的版权归豆瓣及相应权利人所有，请勿二次分发或商用
- 使用本项目产生的任何后果由使用者自行承担

## 更新记录

- **2026-11-30**：重构 README 结构，新增依赖清单、数据说明与目录；修复公众号二维码破图；3 张外链截图迁移至仓库内
- **2023-06**：首发版本，完成豆瓣电影 TOP250 数据爬取

## 作者

本源码首发公众号“**老男孩的平凡之路**”，后台回复“**豆瓣电影250**”免费即可获取。

![公众号二维码](https://raw.githubusercontent.com/mashukui/mashukui/main/wechat2.png)

---

源码免费开源。如有帮助，请给项目点个 star ⭐️，或直接打赏作者 ❤️，感谢您的支持！

| 微信 (WeChat) | 支付宝 (Alipay) |
|:---:|:---:|
| <img src="static/skm_wechat.png" alt="微信收款码" width="200"> | <img src="static/skm_alipay.png" alt="支付宝收款码" width="200"> |

---

我是 [@马哥python说](https://github.com/mashukui) ，一名 10 年程序猿，持续分享 Python 干货中！
