# 直播主题：现代DID方法应用

# 英文主题：Applications of Modern DID Methods

> 直播时间：2025年12月02日

> 来源：数量经济学微信公众号（计量经济学服务中心）
> 
> 数量经济学 &emsp; [计量经济网](https://www.aistata.cn/)  || [AI 工具导航](https://www.aistata.cn/AITools/) || [2017-2026年，10年Stata经典课程](https://www.aistata.cn/)  || [DID专题知识库](https://www.aistata.cn/blogs/DID2023.html)  || [AI 知识库](https://www.aistata.cn/2025AI.html)

> ### [计量经济网](https://www.aistata.cn/)
> 10年间，计量经济网依托于微信公众平台等累积了计量经济学及Eviews、Stata、SPSS、Matlab、Geoda、Python、ArcGIS、R等相关方法及软件操作的优质资源，旨在为大家分享经管人文社科等领域的相关知识，希望能帮助读者更好的学习计量。

&emsp;
# 2025年12月2日--现代DID专题/高级DID



为帮助大家掌握前沿研究方法、强化实证分析能力，2025年12月2日，数量经济学就现代DID前沿方法开展线上专题讲座。

本次讲座首先围绕现代DID基础问题，深入浅出的讲解了现代DID基础问题和异质性处理效应稳健性估计量。随后，详细的介绍了现代DID视角下前向工程与反向工程，并重点剖析了现代DID视角下反向工程存在的问题，引出现代DID倡导的”前向工程”方法，并对现代DiD的”前向工程”流程进行讲解。



# 现代DID基础问题

近期的计量文献研究进展表明，学术界对多时点DID方法存在的问题高度关注，学者们针对事件研究、双重差分等多期渐进政策的因果推断估计方法进行了广泛的讨论。而《中国工业经济》、《数量经济技术经济研究》等期刊一系列论文证据表明，在进行双重差分估计时，需要诊断TWFE估计量是否存在偏误或者负的权重，或者使用事件研究设计和异质性处理效应稳健性估计量。在进行平行趋势检验时，需要进行敏感性分析或者功效分析。

2025年，交叠DID进行异质处理效应分析，主要包括如下几类异质稳健估计量：

- 交叠DID (组别--时期平均处理效应): did_multiplegt
- 交叠DID (组别--时期平均处理效应): eventstudyinteract
- 交叠DID (组别--时期平均处理效应): csdid
- 交叠DID (插补估计量):  did2s
- 交叠DID (插补估计量):  did_imputation
- 交叠DID (插补估计量):  fect
- 交叠DID (堆叠估计量):  stackedev
- 基于TWFE改进的新估计量Wooldridge（2021）
- 局部投影DID
- 平行趋势敏感性检验以及功效分析
- 合成双重差分估计量

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7LHWiaaCwse8RVEV8crcFqj31HJrjUypDSPYqg4mCPQBzRyvOq2sLRJ2A/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)



《数量经济技术经济研究》2025年第10期论文指出的现代代表性异质稳健估计量

因果推断书籍资源

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7LvmX36FL90RaxU9AZ2gu5hjze70OGXQ5ECbw6GpyVr9zXWncPv5Vmpg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=1)

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7LDbdsdaZzUxmW0qFibYklTIx84TXpRt3Oyfn59J4vazMOcm9CGYEicd4w/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=2)



Stata+R--异质稳健估计量

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7LHEs5tYlAQT1ICiaVIemGrbzEaVPoYTInl7CLpKM789L6xAncpJ6ibjMg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=3)



交叠 DID 与异质性处理效应稳健估计方法相关文献

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7LEZiaKFlLB5PtCC15RQhbPVSFfMN4eakedkFicVvhEIYR1dn9GVfB5U6w/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=4)

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7LdGwD4aia0kmSGorNAQ0xO2XtqGCKu39qHCP3L139O2eZziasDl1icwGHQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=5)



[Econometrics期刊发表的关于现代DID核心问题及未来研究方向](https://mp.weixin.qq.com/s?__biz=MjM5NTM4NjU2OA==&mid=2650766077&idx=1&sn=3897fe9ba0dc08e509224bb3081316d7&scene=21#wechat_redirect)

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7LSUsCzcpiak6tkPJnYLKib6bNAAiaibtZ2UicwYnMmSyeo1sW0fCLKwQvCOw/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=6)

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7LrBwQJibROYHPiaziaCSsAsqx13ibV5btL8dL4Ey7pYFhtY56kj1ntbF2rg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=7)



What's trending in difference-in-differences? A synthesis of the recent econometrics literature一文提到的DID未来发展方向

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7LGMgAzKd028mlO7u62UvFRB6eeP9PpFaLxnpZhcLYibibibWhKdSruU0Ag/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=8)



新型异质性稳健双重差分估计量总结

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7Lo4Ip4hiaDgc6ibbhViaCsq1urtH9RRNGPkAOvjSXwibxksqV71PKlw5T9w/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=9)



# **现代DID视角下前向工程与反向工程**

DID的分析框架分为前向工程（对应基于设计的计量）和反向工程（对应基于结构模型的计量）

- 传统的“结构计量先回归再讨论因果效应（反向工程）
- 基于设计的计量先定目标再推导方法（前向工程）

本次讲座以《Difference-in-Differences Designs: A Practitioner’s Guide》、《Modern Difference-in-Differences: Better understanding some of the recent advances》等论文或者PPT为例，系统讲解了现代DID视角下前向工程与反向工程相关的名词概念解释，并指出现代DID分析应摒弃 “先回归、再解释” 的反向工程（基于结构模型的计量），转向 “先定义参数、再选方法” 的前向工程（基于设计的计量），尤其在交错处理场景下。



![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7LtnLHpbfKQA6YKFBMq5fMRaE7IuGf9dCV2PuBZKttibgJqCFE5LDqhGA/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=10)

![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7L63RmlZIfOzxNyGEj2qDicZgjoj3j9zPWeGCgLva7BVIFYicibZyib8kYnA/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=11)



![图片](https://mmbiz.qpic.cn/mmbiz_png/LoQxIpbk4ae4a4kO5JszBAvGk0bGJT7L8AJCMLJzM4usk3ISMILTibhDujBcqWgVr8xDPV8x8DP2rMmgPTduo5g/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=12)



现代DID专题讲座是数量经济学2025年11月--2026年1月推出的系列公开课之一，此次系列讲座将从理论知识与实践操作两方面展示当前AI大模型+机器学习与因果推断前沿方法与应用动态，内容丰富且可操作性强，包括但不限于AI+Stata+Python+R 前沿，专题聚焦AI-Stata-Python-R等工具，涵盖AI大模型、交叠DID前沿、面板数据图形实现、机器学习因果推断检验、机器学习学术应用、Python与R因果推断应用等前沿主题！





## 🌈❤️最新Stata课程--2017-2026年，数量经济学Stata课程已开设10年，10年Stata经典课程报名中！

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/Stata%E8%AF%BE%E7%A8%8B%E5%AE%A3%E4%BC%A0%E5%9B%BE%E7%89%87.png)




# 引言

数量经济学微信公众号从2023年3月开始公开课至今，已进行过多期免费公开分享（直播分享截图等详见视频号动态等）。

最近一次，于2025年11月–2026年1月推出的系列公开课，从理论知识与实践操作两方面展示当前AI大模型+机器学习与因果推断前沿方法与应用动态，内容丰富且可操作性强，包括但不限于AI+Stata+Python+R 前沿。



2025年11月–2026年1月系列公开课聚焦AI-Stata-Python-R等工具，涵盖AI大模型、交叠DID前沿、面板数据图形实现、机器学习因果推断检验、机器学习学术应用、Python与R因果推断应用等前沿主题！目前已经成功举办，具体安排如下：

- AI大模型在机器学习全流程中应用
- 现代DID专题/高级DID
- Lasso机器学习因果推断检验
- 空间DID专题
- 异质性DID专题
- 交叠DID国内新趋势、新进展
- AI大模型赋能DID学术应用
- Stata-Python-R--因果推断方法的图形实现
- Python机器学习因果推断
- 交叠DID国内新操作、新应用
- 因果推断R应用
- 因果推断中介效应

上述12期公开课，全部集中在周二/周四（每一期相关回顾等，可以查看[数量经济学--公开课](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MjM5NTM4NjU2OA==&action=getalbum&album_id=4325410499996155913&scene=21#wechat_redirect)回顾）。

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/20260614190215631.png)

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/20260614190245247.png)

2025年11月–2026年1月系列公开课，介绍并引入了很多前沿软件工具。





![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/souyisou.png)

![](https://stata101.oss-cn-chengdu.aliyuncs.com/fig-metrics/qrcode.jpg)



---


## 🎓 计量经济网

- 10年间，计量经济网依托于微信公众平台等累积了计量经济学及Eviews、Stata、SPSS、Matlab、Geoda、Python、ArcGIS、R等相关方法及软件操作的优质资源，旨在为大家分享经管人文社科等领域的相关知识，希望能帮助读者更好的学习计量。
- 📚 [计量经济网主页](https://www.aistata.cn) — 计量学术科研服务平台
- 🔧 [AI 工具导航](https://www.aistata.cn/AITools/) — AI 工具集合，助你效率翻倍
- 📈 [高级计量及Stata应用课程](https://www.aistata.cn/AITools/) — 2017-2026年，10年Stata经典课程

---



## 💡 温馨提示

> 更多资源，欢迎关注数量经济学微信公众号、计量经济网

---



## 📧 联系我们

如有疑问或建议，欢迎通过 [计量经济网](https://www.aistata.cn) 与我们取得联系。

---

⭐ 如果对你有帮助，请给本仓库一个 Star！
