# ADS2 第一学期 · R 上机课件与答题指南

Applied Data Science 2 · 2026–27 · W1–W15 · 给网页版 AI 与考生共用

## 0｜收到这份文件以后

你在协助一名允许使用 AI 的 ADS2 上机模拟考试考生。把本文作为课程背景和示例库。**如果只收到本文件，先答“已读，请发原题、现场模板要求和可分享的数据结构。”不要把下面的课堂例题当作考题。** 如果已收到题目，直接处理。

### 每道题的作答顺序

1. **读题。** 把题号和每个动词对应起来，先用中文简短说明要做什么、指定方法、方向、输出格式、禁止事项和讨论条数。现场题面与模板优先，其次参考课程讲义、练习和解答。下面的做法可按题意裁剪，不必每次做整套分析。
2. **认清数据。** 一行是什么？独立单位是人、动物、班级还是实验批次？结果变量是什么、什么单位？比较对象是固定值、两个独立样本，还是同一对象的两次记录？重复测量、分组、时间、缺失或抽样限制是否改变方法？纯概率题改为说明一次试验如何生成、事件如何定义。
3. **只问真正缺的内容。** 有足够信息就给解法。没有数据时，不要虚构列名或输出。给能直接运行的最短检查代码，请考生回传允许分享的去标识化摘要。没有看过实际图或运行结果时不得声称已看过、已运行或已确认显著。
4. **按小题给答案。** 中文解释思路，报告正文、图表标签和关键代码注释用简洁英文。返回可以粘入指定模板的 R Markdown。用四个反引号包住整段 Rmd，内部使用三个反引号和 `{r 唯一标签}`。保留已有 YAML、题号和 setup，避免重复标签。代码在 Windows RStudio 新会话内从头可执行，包、文件、变量都在使用前定义。跨题用有意义且不冲突的对象名。
5. **用证据作答。** 说明为什么用该方法、前提是否合理、输出怎样回答原问题。数值用行内 R 更新，或等实际输出再写。只有一道作图题就集中把图做好。题目要求至少 N 条改进，就分点给足 N 条，每条都说明问题、影响和具体改法。末尾检查遗漏和 Knit 风险。
6. **代码风格。** 优先 base R、`dplyr`、`tidyr`、`ggplot2`、`stringr`、`lubridate`、`knitr`。老师常用 `<-`、`$`、`[行, 列]`、`%>%`、`for`、`replicate()`、`sapply()` 和公式 `y ~ group`。只加载实际使用的包。不要为了短而引入陌生框架，不在提交文件中装包、清空环境、打开交互式窗口或使用个人路径。
7. **报错时**先找第一条实质错误，说明哪一行、为什么、替换成什么。尽量保留已有代码和正确结果。若题目只问一个局部问题，直接解决它。

**使用边界。** 这是对讲义、practical、tutorial、problem set、notes 与 solutions 的归纳，代码为按课堂方法重写、精简或修正的例子。补充技巧另行标识。示例数字只属于对应例题。本文不含模拟卷、实际考试数据或任何机房文件。代码里的课程数据文件仅供识别题型，考试时换成现场真实名称、列名和参数。每个独立 R 代码框都从自己的示例输入开始，不要一次粘贴整份文件。

### 看到什么题，先查哪一节

| 英文线索 | 首先判断 | 对应章节 |
|---|---|---|
| estimate, at least, probability, simulate | 生成一次试验，明确事件和抽样机制 | W2、W5、W10 |
| representative, bias, generalise, critique | 谁能入样，哪些人缺席，结论能推广给谁 | W3–4、W6、W13 |
| clean, tidy, inconsistencies, check carefully | 查类型、空值、主键、类别和不合理组合，留下记录 | W7 |
| visualise, illustrate, distribution, relationship | 图是否同时回答题目指定的变量及分组关系 | W8、W15 |
| compare, difference, effect, higher, before/after | 明确差值方向、独立单位、检验对象和前提 | W6、W11、W12 |
| resample, bootstrap, null distribution | 重抽的单位是什么，是否要在 H0 下生成 | W10、W11 |
| power, replicates, type II error, how many more | 给定真实效应，判断 n 是每组数、总数还是配对数 | W14 |
| document, report, knit, troubleshoot | 保留模板、匿名、显示代码、检查输出 | W9、W15、附录 |

## W1｜R 基础与数据结构

**先看对象再操作。** 向量同类型，矩阵也同类型。把组名塞入数值矩阵可把所有值转成字符。混合列用 data frame。向量 `x[1]` 从 1 开始，`x[-1]` 去第一个值，`df[2, ]` 取第二行，`df[2]` 取第二列数据框，`df[[2]]` 取列向量。列表用 `[[i]]` 或 `$name`。`matrix()` 默认按列填，按行填要写 `byrow = TRUE`。留意长度回收，不让 R 悄悄重复短向量。

```r
v <- c(5, 6, 4, 5, 10)
a <- v + 1
a[6] <- a[1] + 3
m <- matrix(sqrt(a), ncol = 3)
round(m, 2)
apply(m, 1, mean)  # 1 = rows, 2 = columns

mice <- read.csv("mice.csv")
str(mice)
mice$Strain <- factor(mice$Strain)
table(mice$Strain, useNA = "ifany")
tapply(mice$Weight, mice$Strain, mean, na.rm = TRUE)
summary(mice$Weight)
quantile(mice$Weight, c(.25, .5, .75), na.rm = TRUE)
```

- W1 题先取 `log10(x)` 再求均值和 SD，与先平均再取对数不同。先检查是否全为正并说明变换后的尺度。
- `is.na(x)` 检查缺失，`x == NA` 不能使用。`as.numeric(factor_x)` 会返回内部编码，读标签数值用 `as.numeric(as.character(factor_x))` 并核查新增的 NA。`levels()` 与 `factor(..., levels = ...)` 控制顺序。
- `rbind()` 追加同结构记录，缺失字段按含义补 NA。`cbind()` 按位置拼列，须确保同一行对应同一对象。按键匹配用 join。若要求另存，用 `write.csv(clean, "clean.csv", row.names = FALSE)`，保留原文件。
- 赋值不会自动打印结果，写对象名或 `print()`。`?t.test`、`args(t.test)` 和 `example()` 适合在控制台查用法。

## W2｜直觉、概率、分布和循环

### 从问题到一次试验

先写事件。至少 k 次用 `>= k`，超过 k 次用 `> k`。`sum(condition)` 是个数，`mean(condition)` 是比例，先检查缺失是否影响分母。每次实验内部的样本量 n 与实验重复次数 B 不同。模拟开头设一次随机种子，循环中不要重复重设同一个种子。用题设的 B，若未给可从 10,000 次起步并检查稳定性。极小概率需要更多次或精确计算。

| R 函数族 | 作用 | 易错点 |
|---|---|---|
| `rnorm(n, mu, sigma)`、`runif(n, a, b)` | 生成观测 | `sd` 填标准差，若给方差要开方 |
| `dnorm(x, mu, sigma)`、`dbinom(k, n, p)` | 连续密度、离散点概率 | 连续变量恰等某点的概率为 0 |
| `pnorm(x, mu, sigma)`、`pbinom(k, n, p)` | 左尾累计概率 | `lower.tail = FALSE` 给严格大于阈值的概率 |
| `qnorm(p, mu, sigma)`、`qt(p, df)` | 分位点 | 上尾 5% 的临界点取左侧累计 0.95 |
| `sample(x, n, replace = ...)` | 从给定候选抽样 | 默认不放回，可重复抽取时显式设 TRUE |
| `rgeom(n, p)`、`rexp(n, rate)` | 离散与连续等待 | 首次成功所需试验次数为几何失败次数加 1 |

**课堂题型一，生日碰撞。** 同一天可以给多人，独立均匀抽取。要找的是至少一对相同。用理论补事件核对模拟。

```r
set.seed(42)
B <- 10000
shared <- function(n) {
  days <- sample(1:365, size = n, replace = TRUE)
  length(unique(days)) < n
}
hit <- replicate(B, shared(26))
p_hat <- mean(hit)
p_exact <- 1 - prod((365 - 0:25) / 365)
c(simulated = p_hat, exact = p_exact,
  MCSE = sqrt(p_hat * (1 - p_hat) / B))

sizes <- 1:50
prob <- numeric(length(sizes))
for (i in seq_along(sizes)) {
  prob[i] <- mean(replicate(1000, shared(sizes[i])))
}
plot(sizes, prob, type = "l", ylim = c(0, 1),
     xlab = "Class size", ylab = "Probability of a shared birthday")
```

**课堂题型二，20 题至少答对 10 题。** 每题独立等概率猜四选一。正确答案独立均匀时，全选 A 与独立猜测通过概率相同。若答案固定每种恰好 5 个，全选 A 只能答对 5 题，独立猜测仍然每题命中率 1/4。改变约束必须改变生成过程。

```r
set.seed(7)
pass <- replicate(10000, {
  key <- sample(rep(LETTERS[1:4], each = 5))
  guess <- sample(LETTERS[1:4], 20, replace = TRUE)
  c(random = sum(key == guess) >= 10, all_A = sum(key == "A") >= 10)
})
rowMeans(pass)
pbinom(9, size = 20, prob = .25, lower.tail = FALSE)
pnorm(91, 86, 5) - pnorm(81, 86, 5)
```

若要模拟成绩，说明正态模型可能产生超出分数边界的值。若要求按实际样本抽人，例如 Chicago2013，使用 `sample.int(nrow(df), 10)` 取得行号，整行抽，保留变量之间关系。`hist()` 的分箱可改变视觉印象，混合多个亚群也可能呈多峰。

## W3–4｜抽样与研究设计

**答题顺序**为目标总体、实际抽样框、选择机制、偏差方向与影响、可行改进。抽样误差是随机波动，反复随机抽样或扩大独立样本可提高精度。抽样偏差来自系统性遗漏或过度代表，单靠增加同一来源的样本无法解决。随机抽样关系到推广，随机分配关系到干预组间的可比性。

| 课堂情境 | 该指出什么 | 可操作的改进 |
|---|---|---|
| 只收集回国后到指定诊所就诊的旅行者 | 轻症或无症状者可能漏掉，缺少全部旅行者的分母 | 界定出行人群并统一随访和筛查，报告分母 |
| 按出生年代比较获奖年龄 | 年轻队列尚未有机会在高龄获奖，观察窗口不一致 | 使用一致随访年龄或考虑删失 |
| 早餐与成绩 | 回忆偏差、社会期许和家庭条件混杂，关联不足以推出因果 | 重复记录并收集事先指定的混杂因素 |
| 敏感行为问卷 | 不应答或不诚实可能低估比例 | 匿名随机应答。若概率 q 回答敏感题，否则回答已知肯定率 r 的无关题，则估计值为 `(observed_yes - (1-q)*r)/q` |

英文答法可仿照 “Recruiting only clinic attendees may underrepresent mild cases. The resulting proportion describes attendees and cannot be generalised to all travellers.” 方向无法判断时明确说不确定。

## W5｜抽样分布与中心极限定理

原始观测的 SD 衡量个体差异。每次抽 n 个独立观测再取均值，反复做得到均值的抽样分布。其标准差是 SEM，理论为 `sigma/sqrt(n)`，用样本估计为 `sd(x)/sqrt(length(x))`，先剔除或正确处理缺失。样本量扩大四倍，SEM 约减半。仅增加 B 会让模拟估计更稳定。独立同分布且方差有限时，n 足够大，标准化均值趋近正态。原始数据仍可偏斜，没有万能的样本量门槛。

```r
set.seed(5)
wing <- read.csv("dragons.csv")$wingspan
wing <- wing[is.finite(wing)]
means <- function(n) {
  replicate(1000, mean(sample(wing, n, replace = TRUE)))
}
hist(wing, xlab = "Wingspan", main = "Observed values")
hist(means(50), xlab = "Sample mean", main = "Samples of 50")
ns <- seq(5, 100, by = 5)
se <- sapply(ns, function(n) sd(means(n)))
plot(ns, se, type = "b", xlab = "Sample size", ylab = "SD of means")
lines(ns, sd(wing) / sqrt(ns), col = "red", lty = 2)
```

这里把样本视为经验总体，有放回重抽。若题目明确有限总体内不重复抽人，就按题意不放回，抽样比例大时应考虑有限总体修正。两枚公平骰子之和有 36 种等可能有序结果，和为 7 的有 6 种。豆机每层独立左右移动，向右次数可用二项分布建模。

## W6｜从科学问题写出假设

- 先说科学问题，再写可观察的结果变量和总体参数。例如设 D 为同一对象的后测减前测，双侧 H0 为 μD = 0，HA 为 μD ≠ 0。若事先只关心下降，H0 为 μD ≥ 0，HA 为 μD < 0，检验在边界 0 计算。
- 题设优先，若未指定通常说明取 α = 0.05。在 H0 及模型假设成立时，得到观察统计量这么极端或更极端结果的概率是 p 值。它不能表示 H0 为真的概率、效应大小或实际重要性。用未四舍五入的 p 作判断。
- 结果写 “reject H0” 或 “fail to reject H0”。不显著时写 “The data provide insufficient evidence of a difference.” 不宣称证明两组相同。I 类错误为 H0 真时误拒，II 类错误为某个真实备择下未拒，功效等于 1 − β。
- 论文批判先查对照、抽样、独立单位、样本量、变量单位、图与结论是否一致、原始数据可核实性和多重比较。W6 巧克力案例要分清饮食共同干预与关注的额外因素，多个终点增加偶然显著机会。每张图应对应一个明确的可测假设，不能把一个终点的证据直接搬给另一终点。

## W7｜获取、检查、清洗与记录

### 7.1 先检查，后更改

老师的顺序是 **Screen → Diagnose → Treat → Document**。先保留原始数据。检查表头、类型、行列、类别、NA、空白、重复、范围和变量间约束。判断是录入错、缺失、可疑但可能真实的观测，还是合理的重复测量。选择保留、标记、按确证规则修正或排除。用代码展示处理前后数量、理由和剩余问题。数据本来干净也要给检查证据。

**导入。** `readLines("file.txt", n = 3)` 先在控制台看分隔符和列名，别打印隐私。逗号用 `read.csv()`，制表符用 `read.delim()` 或 `read.table(..., header = TRUE, sep = "\t")`，单列无表头用 `scan()`。W12 的 `mice_weights.txt` 是逗号分隔，`blood_pressure.txt` 是制表符分隔。数字年份表头可用 `check.names = FALSE` 保留。ID 有前导零时读为字符。不要把 0、999 或空串随意认作缺失，先查数据字典。

**若没法给 AI 原数据，先运行下面的检查。** 替换第一行，回传允许分享的列名、类型、分组和缺失汇总。有敏感字段时先去标识化，不要上传原始个人记录。

```r
raw <- read.csv("Rdata_diamonds_samples100_mdf.csv")
dim(raw)
names(raw)
str(raw)
head(raw, 3)
summary(raw)
colSums(is.na(raw))
head(which(is.na(raw), arr.ind = TRUE))
sum(duplicated(raw))
idx <- duplicated(raw) | duplicated(raw, fromLast = TRUE)
head(raw[idx, ])
table(raw$cut, useNA = "ifany")
```

**课堂案例 A，钻石。** W7 练习按完整记录分析所有变量，102 行中 79 行完整，核实整行重复后余 78 行。这里复现到这一步再查异常。若另一道题只用两列，按那两列判断缺失。`sum(is.na(raw))` 数单元格，`sum(!complete.cases(raw))` 数行。仅在有充分证据时改写或删除。

```r
raw <- read.csv("Rdata_diamonds_samples100_mdf.csv")
full <- raw[complete.cases(raw), ]
clean <- full[!duplicated(full), ]
c(original = nrow(raw), complete = nrow(full), unique = nrow(clean))
table(clean$cut)
fix <- which(clean$cut == "Idea")
clean$cut[fix] <- "Ideal"    # confirmed category in this exercise
length(fix)
clean$volume <- with(clean, x * y * z)
plot(volume ~ carat, data = clean, pch = 16,
     xlab = "Mass (carats)", ylab = "Volume proxy (x * y * z)")
with(clean, text(carat, volume, labels = X, pos = 4, cex = .6))
```

若图中某 ID 可疑，回查原行、尺寸和单位。能确定错误再处理，无法确定可保留并标记，必要时比较包含和去除该点的结果。**不要把所有箱线图离群点删掉。** 仅有一列温度时，两个人体温恰好相同也不代表重复记录。

英文例句 “Of 102 records, 23 were incomplete. For this complete-case analysis, I removed these records and one confirmed duplicate, leaving 78 records.” 如果检查后无问题，列出实际检查项目与结果，再写 “No changes were required for these checks.”

### 7.2 字符串、日期与分类变量

**课堂案例 B，WNV。** 原位置中的空字符串可能让 `anyNA()` 返回 FALSE。保留原列，去括号再拆分。日期有英文月份，电脑区域设置可能不同，转换后核对新增缺失。若英文月份识别失败，可按规则替换月份为数字或用 `lubridate` 指定英文 locale 解析。

```r
library(dplyr)
library(tidyr)
library(stringr)
wnv <- read.csv("wnv.csv")
sum(trimws(wnv$LOCATION) == "", na.rm = TRUE)
z <- wnv %>%
  rename(YEAR = SEASON.YEAR) %>%
  mutate(loc = na_if(str_trim(LOCATION), ""),
         loc = str_remove_all(loc, "[()]"),
         stamp = str_c(TEST.DATE, TIME, sep = " "),
         when = as.POSIXct(stamp, format = "%B-%d-%y %H:%M:%S",
                           tz = "America/Chicago")) %>%
  separate(loc, into = c("latitude", "longitude"),
           sep = ",\\s*", convert = TRUE)
colSums(is.na(z[c("latitude", "longitude", "when")]))
head(z[c("LOCATION", "latitude", "longitude", "stamp", "when")])
```

课堂数据核对点为 4,416 个空位置。若只按陷阱类型统计数量，地点缺失未必需要排除。若画坐标相关图，则限定坐标完整的记录，并说明因此损失的覆盖范围。

**补充速查，按 W7 和 strings.pdf 整理。** `str_squish` 去首尾空白并合并连续空格，`str_to_lower` 统一大小写，`str_detect` 返回逻辑值，`str_extract` 提取首次匹配，`str_replace_all` 替换全部，`str_split_fixed` 固定列数拆分。base R 对应 `trimws`、`tolower`、`grepl`、`grep`、`gsub`、`strsplit`。`^` 锚定开头，`$` 锚定结尾，`[0-9]+` 匹配连续数字，R 字符串里写 `"\\."` 匹配字面小数点。`fixed(".")` 也能按字面匹配。数字转换时不要丢掉小数点、负号或单位含义。

```r
library(stringr)
s <- c("  Control ", "TREATMENT", " ", NA)
s <- str_to_lower(str_squish(s))
s[!is.na(s) & s == ""] <- NA
table(s, useNA = "always")
w <- c("12.5 kg", "9 kg", "check")
valid <- str_detect(w, "^[0-9]+(\\.[0-9]+)? kg$")
kg <- rep(NA_real_, length(w))
kg[valid] <- as.numeric(str_remove(w[valid], " kg$"))
w[is.na(kg) & !is.na(w)]
as.Date("24/12/2026", format = "%d/%m/%Y")
```

### 7.3 长宽转换、汇总、合并

**课堂案例 C，PGP3。** 一行一个 SampleID × measured，先区分完全重复与同键冲突。课上用 `spread` 和 `gather`，下面用课程也出现的 `pivot_wider` 和 `pivot_longer`。出现 list 列通常要先查键，不能自动取均值消去冲突。把类别列按字典编码，连续值转数值后复查。

```r
library(dplyr)
library(tidyr)
pg <- read.delim("Tests_PGP3.txt", na.strings = c("", "NA"))
sum(duplicated(pg))
pg1 <- distinct(pg)   # exact duplicate entries confirmed in this example
bad_keys <- pg1 %>% count(SampleID, measured) %>% filter(n > 1)
head(bad_keys)
stopifnot(nrow(bad_keys) == 0, !anyNA(pg1$SampleID))
wide <- pg1 %>%
  pivot_wider(id_cols = SampleID, names_from = measured,
              values_from = value)
table(wide$sex, useNA = "ifany")
wide <- wide %>%
  mutate(sex = factor(sex, levels = c("1", "2"),
                      labels = c("Male", "Female")),
         elisa.pre.od = as.numeric(elisa.pre.od),
         elisa.od = as.numeric(elisa.od))
colSums(is.na(wide))
long <- wide %>%
  pivot_longer(c(elisa.pre.od, elisa.od),
               names_to = "time", values_to = "od")
long %>%
  group_by(time) %>%
  summarise(n_obs = sum(!is.na(od)), avg = mean(od, na.rm = TRUE),
            SD = sd(od, na.rm = TRUE), .groups = "drop")
```

课堂数据核对点为 2,324 行中有 4 条整行重复，整理后有 580 个样本。年龄组与性别仍有缺失，两列读数各有 580 个有效值。做前后读数比较时，不必仅因年龄组或性别缺失而排除完整对。

- **挑行列。** `filter()` 选行，`select()` 选列，`mutate()` 新建或更改列，`arrange(desc(x))` 排序，`rename(new = old)` 改名，`%in%` 多值筛选。`group_by()` 后 `summarise()` 每组压缩为汇总行，`mutate()` 保留原行数。涉及前后变化先按 ID 分组、时间排序再用 `lag()`，事后 `ungroup()`。
- **并表。** 多周同结构文件用 `list.files(pattern = "\\.csv$", full.names = TRUE)` 先核对清单，`lapply(files, read.csv)` 后 `bind_rows(..., .id = "batch")`。同一个体不同信息用 `left_join(a, b, by = "ID")` 保留左表，`inner_join` 留交集，`full_join` 留并集，`anti_join` 查未匹配。连接前查右表 ID 是否唯一，连接后查行数和缺失。不要依赖行顺序配对。base R 可用 `merge(a, b, by = "ID", all.x = TRUE)`。
- **比例与分母。** `table(group, outcome)` 后 `prop.table(tab, 1)` 为行内比例，`prop.table(tab, 2)` 为列内比例。`n()` 是行数，`n_distinct(ID)` 是不同 ID 数，二者可能都不是可用于检验的完整对数。

## W8｜图形为问题服务

| 要回答的问题 | 课堂优先图形 | 关键细节 |
|---|---|---|
| 单个连续值如何分布 | `hist` 或 `geom_histogram` | 分箱、偏态、多峰、离群值，报告均值与 SD 或中位数与 IQR |
| 独立组有何差异 | 箱线图叠原始点，亦可小提琴图 | 小样本展示每个点。误差线要写明 SD、SE 或 CI |
| 同一对象的变化 | 每个 ID 连线，或差值直方图 | 按时间排序，`group = ID`，画图要与检验方向相符 |
| 两个连续变量有何关系 | 散点图，可加 `geom_smooth` | 用透明度减少重叠，第三个类别可分面，不宣称因果 |
| 类别频数或构成 | `geom_bar()` 或 `position = "fill"` | 已汇总的 y 用 `geom_col()`。并排用 `"dodge"` |
| 多组时间趋势 | 点＋线，按组连接 | 时间为数字或日期，检查年份缺口，特别标注缺失 |

**老师在 W15 用钻石说明怎样选图。** 若问质量、价格和切工三者关系，仅画各切工的价格分布会丢掉质量。用 x 轴质量、y 轴价格、按切工分面，同一张图就能比较相近质量下的价格。大数据用小点和透明度。`aes()` 内映射变量，外面设固定样式。

```r
library(ggplot2)
g <- ggplot(diamonds, aes(x = carat, y = price)) +
  geom_point(size = .35, alpha = .18, colour = "steelblue4") +
  facet_wrap(~ cut) +
  labs(x = "Mass (carats)", y = "Price (USD)",
       title = "Diamond price and mass by cut") +
  theme_classic()
print(g)
```

**W8 队列与 GDP 案例。** 组间图用箱线加抖动点，避免把箱线图的离群点重复画两次。长表按国家分组画年份趋势，`check.names = FALSE` 避免年份前多一个 X。先转换再仅删除分析所需变量的缺失，记录数量。趋势图遇缺年不要凭空补值。

```r
library(ggplot2)
library(dplyr)
library(tidyr)
cohort <- read.csv("inflammation_cohort.csv")
table(cohort$severity, useNA = "ifany")
cohort$severity <- factor(cohort$severity,
  levels = c("Control", "Mild", "Moderate", "Severe", "Critical"))
set.seed(8)
ggplot(cohort, aes(severity, crp)) +
  geom_boxplot(outlier.shape = NA) +
  geom_jitter(width = .15, height = 0, alpha = .18, size = .6) +
  labs(x = "Severity", y = "CRP") + theme_classic()

gdp <- read.csv("GDP.csv", check.names = FALSE)
sel <- gdp %>%
  pivot_longer(-CountryName, names_to = "Year", values_to = "GDP") %>%
  mutate(Year = as.integer(Year)) %>%
  filter(CountryName %in% c("Germany", "France", "Italy", "Greece"),
         Year %in% c(seq(1960, 2010, 10), 2018))
sum(is.na(sel$GDP))
trend <- drop_na(sel, GDP)
ggplot(trend, aes(Year, GDP / 1e9, colour = CountryName)) +
  geom_line() + geom_point() +
  labs(x = "Year", y = "GDP (billion current USD)", colour = "Country") +
  theme_classic()
```

**补充速查。** 若明确要求每点标数值，加 `geom_text(aes(label = round(GDP / 1e9, 1)), vjust = -0.6)` 并查重叠。`facet_grid(rows ~ cols)` 二维分面。线性趋势可用 `geom_smooth(method = "lm", formula = y ~ x)`，平滑趋势按题用 `"loess"`。指定整体拟合时，避免让分组颜色被拟合层继承。对数轴先查非正值，`scale_y_log10()` 的刻度显示原尺度值，`aes(y = log10(y))` 要标明对数单位。只放大图用 `coord_cartesian()`，设 scale limits 可能在统计计算前移除数据。需要另存时 `ggsave("plot.png", plot = g, width = 7, height = 4, dpi = 300)`。

## W9｜R Markdown 与可复现报告

优先使用现场模板。文档结构是 YAML、Markdown 解释和可执行代码块。`knitr` 先运行代码生成 Markdown，Pandoc 转换，PDF 通常经 LaTeX 生成。Knit 使用新环境，控制台中创建过的对象必须在文档内重建。相对路径以实际 Rmd 所在文件夹为起点。报告中避免打印 `getwd()` 和个人目录。

| 设置 | 是否运行 | 是否显示代码 | 是否显示结果 |
|---|---|---|---|
| 默认 `echo = TRUE` | 是 | 是 | 是 |
| `echo = FALSE` | 是 | 否 | 是 |
| `include = FALSE` | 是 | 否 | 否 |
| `eval = FALSE` 且 echo 为 TRUE | 否 | 是 | 否 |

用 `knitr::kable(head(df))` 展示紧凑表格，行内 R 生成统计数字。主分析要显示代码，不照搬旧示例的全局隐藏设置。`message = FALSE` 可隐藏载包消息，先处理警告再考虑是否隐藏。正文可用 `$H_0$`、`$\mu$` 等数学排版，公式在实际 Rmd 中用单个反斜杠。下面附录有完整示例。

**补充速查，R Markdown。** 代码块的 `fig.width` 和 `fig.height` 按英寸计，`out.width = "85%"` 控制排版宽度，`fig.align = "center"` 可居中，`fig.cap` 添加图注。表格用 `knitr::kable(x, digits = 2, caption = "Group summaries")`。需要插入已有图片时用 `knitr::include_graphics("Bridge.png")` 并注明实际来源。若图只存到变量里，记得输出图对象。循环内使用 `print(g)`。

**本地例子提醒。** W9 的 `mouse_report.Rmd` 是结构示范，读取的是 `mouse_report.csv`，使用小写 genotype、age、weight。本地 `mice.csv` 实际是 Number、Strain、Sex、Age、Weight。题目使用哪个表就按那个表的 `names()` 写。另一份 stopping-distance 示例展示改变筛选条件后让样本数、均值和图一起更新。

## W10｜用模拟比较均值

**分清三种问题。** 已知分布下的事件概率按题意生成，H0 下的 p 值要按零假设生成，功效要在指定真实效应下重复整个检验。三种题最终都可能写 `mean(条件)`，前面的数据生成过程决定含义。

### 10.1 课堂的班级成绩题

第一问比较一个随机均值和固定的 40。第二问比较两个随机班级，每轮必须重新生成两个班，不能把其中一班替换为其期望。第三问要把每个学生的原始分数先转成百分位再平均。因为转换非线性，平均值的排序可能翻转。

```r
set.seed(10)
B <- 10000
regular <- replicate(B, mean(runif(26, 0, 100)))
unlucky <- replicate(B, mean(runif(26, 0, 80)))
c(below_40 = mean(regular < 40), win = mean(unlucky > regular))
hist(regular, breaks = 30, xlab = "Mean score", main = "Classes of 26")
abline(v = 40, col = "red", lty = 2)
score <- function(x) 100 * pnorm(x, mean = 50, sd = 10)
mean(score(c(64, 63, 62, 59)))
mean(score(c(70, 63, 61, 56)))
```

第一问概率约 0.04，第二问约 0.08。若漏题影响的是原始分而非百分位，应先 `rnorm(26, 40, 8)` 再按全国分布转换。若每班人数和均值都变化，每次先生成班级层参数，再生成学生。全国百分位以学生为单位，比较班均分则以班级为单位。W10 Problem Set 的列表思路如下，`findInterval` 是加速课堂逐项比较的补充写法。

```r
set.seed(100)
K <- 10000
classes <- lapply(seq_len(K), function(i) {
  n <- sample(5:40, 1)
  rnorm(n, mean = rnorm(1, 50, 5), sd = 10)
})
national <- sort(unlist(classes))
pct <- function(x) {
  100 * findInterval(x, national, left.open = TRUE) / length(national)
}
normal_means <- sapply(classes, function(x) mean(pct(x)))
bad_means <- replicate(K, mean(pct(rnorm(26, 40, 8))))
mean(bad_means > normal_means)
```

这里用离散均匀班级人数，百分位按严格低于该分数的比例。若题目指定取整方法或并列分数的规则，以原题为准。“胜过随机一班”和“在全国所有班级中垫底”是不同事件，后者每次要与同一轮所有其他班的最小均值比较。

### 10.2 何时重抽，何时打乱

- 经验 bootstrap 通常在组内有放回地抽原样本量，计算统计量的重复分布，可估计标准误、百分位区间。配对资料重抽完整对或差值。原样本直接重抽得到的均值差分布一般围绕观测差，不能直接当零分布。
- 若指定按 H0 模拟，按题设给的共同分布生成，或明确解释如何将数据平移到 H0。若明确两组标签在 H0 下可交换，可用置换法，合并后无放回打乱，保留原两组人数。等均值本身不足以保证可交换。若题目指定 bootstrap、理论推导或 t 检验，不能擅自换成置换。
- 下例为补充对照，用内置数据展示两个算法，假定独立且在置换零假设下可交换。`abs` 对应以 0 为中心的双侧极端程度。右侧取 `>=`，左侧取 `<=`。蒙特卡洛置换用加一修正，模拟零次命中不能断言真实概率为零。

```r
set.seed(101)
x <- with(iris, Sepal.Length[Species == "setosa"])
y <- with(iris, Sepal.Length[Species == "versicolor"])
obs <- mean(x) - mean(y)
B <- 10000
boot <- replicate(B, {
  mean(sample(x, length(x), replace = TRUE)) -
    mean(sample(y, length(y), replace = TRUE))
})
quantile(boot, c(.025, .975))
pool <- c(x, y)
null <- replicate(B, {
  ix <- sample.int(length(pool), length(x))
  mean(pool[ix]) - mean(pool[-ix])
})
(1 + sum(abs(null) >= abs(obs))) / (B + 1)
```

## W11｜单样本 t 检验与手算

**适用问题。** 连续结果的总体均值是否偏离给定参考值？明确单位、抽样和独立性、分布与极端值。正态总体下样本均值和样本方差独立，估计总体标准差会引入额外不确定性，因此用 t 分布，小自由度时尾部更厚。正态性可选直方图、Q-Q 图或 Shapiro–Wilk 并解释，独立性靠设计判断。小样本极端值比大样本轻微非正态更值得关注。

```r
x <- scan("barley.txt", quiet = TRUE)
summary(x)
stopifnot(all(is.finite(x)))
qqnorm(x)
qqline(x, col = "red")
mu0 <- 50
n <- length(x)
se <- sd(x) / sqrt(n)
t_obs <- (mean(x) - mu0) / se
df <- n - 1
p_two <- 2 * pt(-abs(t_obs), df)
ci <- mean(x) + c(-1, 1) * qt(.975, df) * se
fit <- t.test(x, mu = mu0)
c(t = t_obs, df = df, p = p_two, lo = ci[1], hi = ci[2])
fit
```

W11 大麦例按参考解答用双侧，50 瓶样本均值约 45.82 g，95% CI 约 44.37 到 47.27 g。若题目事先只问平均量是否低于 50 g，改用 `alternative = "less"`，左尾 `pt(t_obs, df)`，右尾用 `pt(t_obs, df, lower.tail = FALSE)`。均值不能回答“每一瓶都合格吗”。`dt` 求密度，`pt` 求累计概率，`qt` 求临界点。单侧检验默认给单侧区间，若另报双侧区间要注明。

**若要求仿照 W11 检查样本均值和 SEM 的关系**，反复有放回抽样，记录均值和 SEM，画散点并可加直线。斜率不显著只能说没发现明显线性关系，不足以证明独立。

```r
set.seed(11)
x <- scan("barley.txt", quiet = TRUE)
sim <- replicate(1000, {
  z <- sample(x, length(x), replace = TRUE)
  c(avg = mean(z), se = sd(z) / sqrt(length(z)))
})
tab <- as.data.frame(t(sim))
plot(se ~ avg, tab, xlab = "Sample mean", ylab = "Standard error")
abline(lm(se ~ avg, data = tab), col = "red")
```

W11 的 OrionTemp 练习把整份温度表作为抽样池。每轮随机抽取一组人，记录 `t.test(sample_values, mu = 37)$p.value`。画累计显著次数可用 `cumsum(pvals < .05)`，要比例再除以 `seq_along(pvals)`。先核对总体均值是否符合 H0，只有 H0 成立时拒绝比例才估计 I 类错误率。

## W12｜独立、配对、单侧与非参数检验

### 12.1 选择和解释

| 研究设计和目标 | 课堂函数 | 需要说明 |
|---|---|---|
| 一组与常数 | `t.test(x, mu = mu0)` | 独立样本，检查 x 的分布 |
| 两组不同个体，比均值 | `t.test(x, y)` | 默认 Welch，允许方差不同，分组看分布 |
| 独立且采用等方差模型 | `t.test(x, y, var.equal = TRUE)` | 说明共同方差依据，df = nx + ny − 2 |
| 同一对象前后或匹配对 | `t.test(after, before, paired = TRUE)` | 对之间独立，检查差值。等价于差值对 0 的单样本 t |
| 独立两组秩比较 | `wilcox.test(x, y, paired = FALSE)` | Mann–Whitney U / Wilcoxon rank-sum，关心分布或秩 |
| 配对或单样本秩比较 | `wilcox.test(after, before, paired = TRUE)` 或 `wilcox.test(d, mu = 0)` | Wilcoxon signed-rank，对差值按绝对值排秩并考虑符号，位置解释要求差值对称 |

先定义 `x - y`。greater 对应 x 更高，less 对应 x 更低，different、has an effect 通常双侧。公式接口按因子水平决定减法顺序，先看 `levels()` 或明确取两个向量。题目问均值时，秩检验没有直接检验均值。Mann–Whitney 若要解释为位置或中位数差异，要给出形状相近等额外条件。若题目严格要求均值，考虑适当的均值推断方法并讨论局限。转换变量后也要说明解释尺度发生什么变化。

**与老师例题对照。** ToothGrowth 先比较长度与 8.5，再看给药方式。剂量也与牙长有关，若问剂量影响，应分剂量画图和比较，报告多次比较限制。iris 比较两个物种，不把第三个混进检验。课堂用 `var.test` 辅助讨论方差，F 检验依赖正态性，p 大无法证明等方差。Welch 不要求这个预检。题目要求手算时照下面核对。

```r
data(iris)
x <- iris$Sepal.Length[iris$Species == "setosa"]
y <- iris$Sepal.Length[iris$Species == "versicolor"]
rbind(setosa = c(n = length(x), avg = mean(x), SD = sd(x)),
      versicolor = c(n = length(y), avg = mean(y), SD = sd(y)))
shapiro.test(x)
shapiro.test(y)
var.test(x, y)
fit <- t.test(x, y, var.equal = FALSE)
fit
a <- var(x) / length(x)
b <- var(y) / length(y)
t_obs <- (mean(x) - mean(y)) / sqrt(a + b)
df <- (a + b)^2 / (a^2 / (length(x) - 1) + b^2 / (length(y) - 1))
2 * pt(-abs(t_obs), df)
```

若题目要求 pooled Student，先算 `sp2 = ((nx-1)*var(x) + (ny-1)*var(y))/(nx+ny-2)`，再用 `sqrt(sp2 * (1/nx + 1/ny))` 作 SE。报告 t、df、p、均值差、CI 和差值方向，Welch 的 df 可以有小数。

### 12.2 配对题和秩检验

W12 血压文件每行一个人。用“前减后”使降幅为正。若原题问有无改变，用双侧。若事先明确只问是否降低，改用 greater。`shapiro.test` 适用于 3 到 5000 个非缺失值，p 大只说明偏离正态的证据不足。检查差值时不要求前后两组方差相等。

```r
bp <- read.delim("blood_pressure.txt")
stopifnot(!anyNA(bp$patient), !anyDuplicated(bp$patient))
ok <- complete.cases(bp[c("bp_before", "bp_after")])
table(ok)
pre <- bp$bp_before[ok]
post <- bp$bp_after[ok]
d <- pre - post
qqnorm(d)
qqline(d, col = "red")
t.test(pre, post, paired = TRUE)
```

本例 120 对，平均降幅约 5.09，双侧 p 约 0.00113。反过来减，t 和区间方向都会反过来。若原数据是长表，先看每个 ID 和时间点的计数，处理重复，宽化到一人一行，再整对处理缺失。不能把两列分别 `na.omit()` 后按位置凑对。

**W12 土壤题的课堂选择。** 两块地的分布呈双峰，题设方向 A 更高。参考解答选单侧秩和检验。下例显式用近似法处理并列值。对秩比较证据不足，不据此断言 A、B 均值相等。

```r
A <- c(10.2, 10.7, 15.5, 10.4, 9.9, 10, 16.6,
       15.1, 15.2, 13.8, 14.1, 11.4, 11.5, 11)
B <- c(8.1, 8.5, 8.4, 7.3, 8, 7.1, 13.9, 12.2,
       13.4, 11.3, 12.6, 12.6, 12.7, 12.4, 11.3, 12.5)
wilcox.test(A, B, alternative = "greater", exact = FALSE)
```

## W13｜规划分析和讨论局限

按 **OSEMN** 写计划。以术后与三周后疼痛评分为例，若题目只要求计划，用有顺序的操作和判断就可以。

1. **Obtain。** 明确目标人群、时间点和主要结局。收集最少必要变量。使用稳定的匿名研究 ID，身份对照表由授权人员分开保存。记录单位、批次、访问权限和备份方案。
2. **Scrub。** 约 50 份周表先统一字段、日期和编码，记录文件来源。查 ID × 时间点、0–10 合法范围、失访及原因。缺失可能关联恢复状况，不能一律填零。对照原始数据保留修改日志。
3. **Explore。** 画每人的配对轨迹和差值分布，按需要分层。报告入组人数、各时点观测数、完整对数，以及失访者与留存者有无可见差异。
4. **Model。** 疼痛是有序等级。解释能否把变化当作近似连续量再选检验，考虑极端值、差值对称性和重复测量。不能仅凭两列数据就选独立检验。可用模拟数据测试代码能否发现重复、缺失、越界和错配。
5. **iNterpret。** 说明变化大小和不确定性。自然恢复、用药和无对照会限制因果解释。按题意给改进，例如加入合适的对照组、统一随访窗口、记录止痛药使用。共享前核对知情同意、隐私、许可与可复现说明。

英文答法 “Patients with more severe symptoms may be less likely to return. If so, complete pairs could overstate improvement. Recording reasons for loss to follow-up would help assess this bias.”

## W14｜功效、效应量和样本量

**先写清问题中的数字各代表什么。** α 是可接受的 I 类错误率，β 是给定备择下的 II 类错误率，power = 1 − β。其他条件相同时，独立样本更多、目标差异更大、SD 更小或 α 更宽松一般提高功效，提高 α 也增加假阳性风险。不要为得到显著结果而事后改方向、加样本或变阈值。

### 14.1 题目指定公式或求人数

`power.t.test` 中 `n, delta, sd, sig.level, power` 恰好一项未知。求 n 就填 `n = NULL`、给定目标 power。求功效就给 n 并留 `power = NULL`。求其他量要注意默认的 `sd = 1`、`sig.level = .05`，待求项显式设 NULL。

| type | n 指什么 | sd 指什么 |
|---|---|---|
| `"one.sample"` | 独立个体数 | 原始观测 SD |
| `"two.sample"` | 等人数设计中的每组人数 | 假定共同组内 SD 或合并 SD |
| `"paired"` | 完整配对数 | 同一对内的差值 SD，不能直接拿前测 SD |

`delta` 是原单位的目标均值差。标准化的 Cohen's d 可用差值除以合并 SD，说明正负方向或报告绝对值。若用 d 作为 delta，就把 sd 设为 1。`power.t.test` 用 `"one.sided"` 或 `"two.sided"`，而 `t.test` 单侧写 `"less"` 或 `"greater"`。同一检验的方向在模拟、计算、报告中保持一致。

```r
plan <- power.t.test(n = NULL, delta = .25, sd = .42,
                     sig.level = .05, power = .8,
                     type = "two.sample", alternative = "two.sided")
per_group <- ceiling(plan$n)
c(per_group = per_group, total = 2 * per_group)

ns <- seq(5, 100, by = 5)
pow <- sapply(ns, function(n) {
  power.t.test(n = n, delta = 3, sd = 10, sig.level = .05,
               type = "one.sample", alternative = "one.sided")$power
})
plot(ns, pow, type = "b", ylim = c(0, 1),
     xlab = "Sample size", ylab = "Power")
abline(h = .8, col = "red", lty = 2)
```

咖啡与 GPA 例题计算得约 45.29，向上取整为每组 46，共 92 人。如问还要招多少人，按各组分别计算 `max(0, per_group - current_n)` 再相加。若题目给丢失率 r，按 `ceiling(required / (1-r))` 规划招募数，写明假设。不能把一组 10 人加一组 10 人输入为 `n = 20`。

### 14.2 题目指定 simulation

W14 身高练习假设真实均值为 178，H0 边界为 175，检验是否更高。每轮生成新数据再做检验，统计拒绝比例。若题目要求 100,000 次，就将 B 改为 `1e5`。在普通双侧 t 检验下若要与双侧模拟的两个拒绝域精确对应，可在 `power.t.test` 中指定 `strict = TRUE`。

```r
set.seed(14)
B <- 10000
pvals <- replicate(B, {
  heights <- rnorm(10, mean = 178, sd = 10)
  t.test(heights, mu = 175, alternative = "greater")$p.value
})
c(power = mean(pvals <= .05), beta = mean(pvals > .05))
power.t.test(n = 10, delta = 3, sd = 10, sig.level = .05,
             type = "one.sample", alternative = "one.sided")$power
```

如果研究是两个随机组，每轮都要抽两组。例如 W14 减重练习假设 placebo 为 130，drug 为 117，组内 SD 都是 30，每组 10 人。以下按事先指定药物降低体重的单侧等方差模型示范。若题意为任意改变，改成双侧。

```r
set.seed(140)
pvals <- replicate(10000, {
  drug <- rnorm(10, 117, 30)
  placebo <- rnorm(10, 130, 30)
  t.test(drug, placebo, var.equal = TRUE,
         alternative = "less")$p.value
})
mean(pvals > .05)
```

**用课堂 BMI 数据对照报告。** 核对组顺序后复现 W14 等方差例。这里的观察差值用于演示，正式设计优先用预先定义的有实际意义的差异。事后功效不是对零假设的独立证据。

```r
bmi <- read.csv("losing-weight.csv")
table(bmi$Conditions)
x <- with(bmi, bmi[Conditions == "drug"])
y <- with(bmi, bmi[Conditions == "placebo"])
nx <- length(x)
ny <- length(y)
sp <- sqrt(((nx - 1) * var(x) + (ny - 1) * var(y)) / (nx + ny - 2))
diff_xy <- mean(x) - mean(y)
fit <- t.test(x, y, var.equal = TRUE)
fit
c(diff = diff_xy, pooled_sd = sp, signed_d = diff_xy / sp)
```

“Mean BMI was 0.95 units lower in the drug group than in the placebo group (drug minus placebo, 95% CI −1.96 to 0.06, t(118) = −1.86, p = 0.066). At the 5% level, the evidence was insufficient to conclude that the population means differed.” 在 PDF 中负号可用普通 ASCII 减号或 LaTeX 数学格式。

**伪重复。** 一只动物有多个细胞读数、一个培养批次有多张图，不等于有同样多个独立实验单位。先判断处理随机分配到哪一级。可按独立单位汇总再比较，或说明需要处理层级相关性的方法。报告独立单位数、每单位的技术重复和局限。

## W15｜老师怎样看上机报告

W1 Lecture 第 36 页明确允许在 ADS2 考核中使用 AI，也强调对所用方法的解释。W15 Slides 第 4–7、9–14、16–22 页介绍正式考试。**正式考试示例**为 3 小时，3 道题各 25%，R Markdown 报告占 25%。模拟练习的时长、题数、可用工具和提交方式一律按当天说明。报告分还考虑布局、可读性、代码和解释，不能把全部报告分等同于成功生成 PDF。

- **题面用语。** “if any” 也要证明检查过。“explain your choice” 要结合设计和前提。“using simulation” 要展示生成与重复过程。“there is no need to …” 可省略该步。“use …” 采用指定方法。“at least N” 要能数出 N 条独立论点。
- **提交。** 按课堂正式示例，用四位 roll number 为文件命名，YAML 的 author 也只填带引号的四位号，保留前导零。不要把学号、姓名、用户名、个人路径带入正文、代码、图片或输出。题面若给模板，保留其 title、日期和结构。优先提交含完整作答与代码的 PDF，具体文件类型按现场说明。
- **机房。** 课堂说明列出基础包、tidyverse、dplyr、ggplot2、tidyr、stringr、lubridate、rmarkdown、knitr、tinytex。禁止与他人通信及使用手机、外部存储设备和外部应用。不要把允许使用 AI 理解为可上传任意原始数据或忽略现场规定。
- **引用。** Course Handbook 第 7、9 节要求说明借用内容和代码来源，用自己的话解释代码。复制网页代码时在旁边注明实际 URL、访问日期、作用。按题面要求说明 AI 使用，不编造工具、出处或查阅日期。若有适用的正式引用要求，遵循课程 Harvard 格式。
- **排错。** 先保存并尽早试 Knit。R 错误先查第一个失败块、括号、区分大小写、缺包、列名与相对路径。重复块名改成 `q1-import`、`q2-test` 等。YAML 使用空格缩进。LaTeX 错误查不支持的 Unicode、未闭合公式和原始 LaTeX 的特殊符号。必要时在 `pdf_document:` 下缩进设置 `keep_tex: true`，或保留中间 Markdown 查错。代码和注释主动断行防越界。若临近截止仍失败，按现场说明向老师报告并提交允许的现有成果。

## 附录 A｜完整 Rmd 课堂示范，前后测量

这是可独立练习的 W12 小鼠数据示例。文件放在 `mice_weights.txt` 旁。`"0000"` 仅作演示。现场已有模板就只取需要的段落，替换变量、设计、假设和文字。没有实际数据时不能直接沿用下文结论。

````markdown
---
title: "Paired measurements"
author: "0000"
output: pdf_document
---

```{r setup}
knitr::opts_chunk$set(echo = TRUE, message = FALSE,
                      fig.width = 5.5, fig.height = 3.4)
library(ggplot2)
library(tidyr)
```

## Question and data checks

Does mean weight change over the three weeks? Each row represents
one mouse. I checked the identifiers and both measurements before
forming pairs.

```{r q1-import}
m <- read.csv("mice_weights.txt")
str(m)
colSums(is.na(m))
sum(duplicated(m))
summary(m[c("before", "after")])
stopifnot(!anyNA(m$ID), !anyDuplicated(m$ID))
ok <- complete.cases(m[c("before", "after")])
pairs <- m[ok, ]
d <- pairs$after - pairs$before
```

There were `r nrow(m)` records and `r length(d)` complete pairs.
I excluded `r sum(!ok)` records with missing weights because
the change requires both measurements.

## Visualisation

```{r q1-plot}
long <- pivot_longer(pairs, c(before, after),
                     names_to = "time", values_to = "weight")
long$time <- factor(long$time, levels = c("before", "after"))
ggplot(long, aes(time, weight, group = ID)) +
  geom_line(alpha = .5, colour = "steelblue4") +
  geom_point() +
  labs(x = "Time", y = "Weight", title = "Weight by mouse") +
  theme_classic()
```

Each line connects measurements from the same mouse.
Weight increased in `r sum(d > 0)` of `r length(d)` complete pairs.

## Hypotheses and assumptions

Let $D$ be weight after the diet minus weight before the diet.
I tested $H_0: \mu_D = 0$ against $H_A: \mu_D \ne 0$ at
$\alpha = 0.05$. The question allows a change in either direction.
I assume that different mice are independent. A paired t-test
uses the within-mouse differences.

```{r q1-assumptions}
normality <- shapiro.test(d)
normality
```

The Shapiro-Wilk test gave little evidence against normality
of the differences, although it has limited power in a small sample.

## Results and limitations

```{r q1-test}
fit <- t.test(d, mu = 0, alternative = "two.sided")
fit
ci <- round(fit$conf.int, 2)
```

The mean change was `r round(mean(d), 2)` units
(95% CI `r ci[1]` to `r ci[2]`,
$t(`r fit$parameter`) = `r round(fit$statistic, 2)`$,
$p = `r signif(fit$p.value, 3)`$).
The data provide evidence of an increase in mean weight.
Without a concurrent control group, the increase cannot be
attributed to diet alone.
````

## 附录 B｜交卷前对照与常见误读

1. 每个小问有对应答案吗？限制的方法、图、单侧方向、重复次数和要求的讨论条数是否满足？
2. 输入是现场文件吗？逐列核实类型、分组、单位和差值顺序。先运行再解释。题面给了单位就把它补在 y 轴和结果里。
3. W12 Problem Set notes 第 7 页有一句把小鼠前后测写成 unpaired，但示例代码为 paired。同一只鼠重复测量应配对，正态性关注差值。
4. W14 讲义第 26 页的样本量示意中 n 和 power 同时为空，实际计算要填目标功效。W14 Tutorial notes 的减重模拟片段只抽了一组和常数比，若题面是两个随机组，两组都要模拟。
5. 课件中若有“p 大证明正态”或“不显著就没有差异”的简写，改为证据不足。保留效果大小、区间、单位和适用范围。大小写、包名、参数及括号按 R 语法复核。
6. 最后从头 Knit，打开输出检查标题、匿名、图例、代码可见性、引用、边界和页数。不要提交这份指南或其中无关例题。

### 回答新题时的英文句型

按实际结果改写，交卷前清除占位符。没有对应数据时，先给出如何获取结果的代码。

- 处理记录 “I checked [variables] for [problem]. I [action] because [evidence], leaving [n] independent units for analysis.”
- 独立两组 “Each participant contributed one measurement to one group. I used Welch’s two-sample t-test to compare mean [outcome] without assuming equal population variances.”
- 有方向的检验 “I defined the change as [A] minus [B]. The question specified an increase in advance, so I used the upper tail.”
- 模拟 “In each of [B] repetitions, I generated [n] observations from [model] and calculated [statistic]. The estimated probability of [event] was [proportion].”
- 样本量 “Assuming a common SD of [s], a two-sided test at the 5% level requires [n] participants per group to detect a difference of [delta] with 80% power.”
- 讨论 “The estimate applies to [sampled population]. Because [specific limitation], it may [consequence]. A follow-up study could [concrete improvement].”

**资料索引。** 上述周次对应 ADS 各周目录，重点依据 W1–6 讲义与习题、W7 两讲及 Practical solutions 和 Problem Set notes、W8 可视化讲义与两套练习、W9 Tutorial 与 Rmd 示例、W10–11 Practical 与 Problem Set solutions、W12 Pre-lecture、Practical example code 和 Problem Set notes、W13 Lecture 与 Tutorial notes、W14 Lecture 1 slides 及两套 notes、W15 Slides 和 ADS2 Course Handbook。朋辈辅学与 data-transformation_zh_cn、data-visualization_zh、strings、rmarkdown 速查表用于辅助查语法，不作为评分标准。
