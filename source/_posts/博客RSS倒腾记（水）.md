---
title: 博客RSS倒腾记（水）
date: 2026-12-09 10:22:58
tags:
  - rssbot
  - 水
---

队内rssbot上线了，于是圆周率严肃为自己的博客加入RSS功能，下面记录一下简单的 ~~调教~~ 配置过程

首先是生成rss，经过搜索，可以使用[`hexo-generator-feed`](https://github.com/hexojs/hexo-generator-feed)模块，然后在配置中加入

```yaml
feed:
  enable: true
  type:
    - atom
    - rss2
  path:
    - atom.xml
    - rss2.xml
  limit: 20
  hub:
  content:
  content_limit: 140
  content_limit_delim: ' '
  order_by: -date
  icon: images/PiYuanZhouLv.png
  autodiscovery: true
  template:
```

接下来就是`hexo g`辣~

话是这么说，但是……

![alt text](image.png)

HTML就算了，你怎么连CSS都summary啊喂！

圆周率于是继续搜索，找到[一篇博客](https://blog.jumaoo.top/posts/136aac30/)记载了如何解决，但是时过境迁，generate-feed已经不是通过自己的模板生成rss了

经过简单的代码审计，我们不难发现，generate-feed调用了一个叫做`feedsmith`的模块生成最终内容，而这个模块仅负责生成/解析feed文件，所以我们只能对模块代码开刀

![alt text](image-1.png)

![alt text](image-2.png)

通过简单的检视，我们可以找到生成summary的代码如下：

```js
function composeItemDescription(post, feedConfig) {
  const { content_limit, content_limit_delim } = feedConfig;

  if (post.description) {
    return post.description;
  } else if (post.intro) {
    return post.intro;
  } else if (post.excerpt) {
    return post.excerpt;
  } else if (post.content) {
    const short_content = post.content.substring(0, content_limit || 140);
    if (content_limit_delim) {
      const delim_pos = short_content.lastIndexOf(content_limit_delim);
      if (delim_pos > -1) {
        return short_content.substring(0, delim_pos);
      }
    }
    return short_content;
  }
  return '';
}
```

可以看到，它会优先读取文章定义的description/intro/excerpt，然后才尝试将内容截断

于是我们只需要把post.content改成过滤了不可见部分的content即可，这里干脆fork一下，方便npm下载

```sh
npm install hexo-generator-feed@https://github.com/PiYuanZhouLv/hexo-generator-feed.git#master
```

然后就好了~

![alt text](image-3.png)

简单在首页加上rss icon