# Python 基础问答

## 符号与术语读法（symbols & terms）

| 词 | 中文 | 读音 |
|---|---|---|
| integer（`int`） | 整数 | <small>/ˈɪntɪdʒər/，"IN-ti-jer"，g 发 j 的音</small> |
| syntax | 语法 | <small>/ˈsɪntæks/，"SIN-tax"</small> |


| 符号 | 中文 | 英文 <small>音标</small> |
|---|---|---|
| `[ ]` | 方括号 / 中括号 | square brackets <small>/skwɛr ˈbrækɪts/</small>，口头常说 brackets |
| `{ }` | 大括号 / 花括号 | curly braces <small>/ˈkɜːrli ˈbreɪsɪz/</small>，口头常说 braces |
| `( )` | 圆括号 / 小括号 | parentheses <small>/pəˈrɛnθəsiːz/</small>，口头常说 parens <small>/pəˈrɛnz/</small> |
| `_` | 下划线 | underscore <small>/ˈʌndərskɔːr/</small>（Python 名字里用它连接单词，如 `all_movies`） |
| `-` | 横杠 / 连字符 | hyphen <small>/ˈhaɪfən/</small>，也叫 dash（Python 名字里**不能**有横杠，只能用下划线） |
| `#` | 井号（注释） | hash <small>/hæʃ/</small>，也叫 pound sign；`# 这是注释`，这一行 `#` 后面的内容不运行 |

# 例题 1：`get_top_movies(year)`（主文档原题）

## 1. `append` vs `extend`（第 1 块）

- list 是有序、可变（mutable）的序列，可以装任何类型（any type），也可以嵌套（nested list）。
- 两者都加到末尾（end）：`append(x)` 把 x 当成 **1 个元素**（element）放进去；`extend(x)` 把可迭代对象（iterable）x **拆开逐个**放进去。
- 选择：加一个元素用 `append`；合并另一个列表用 `extend`。
- C++ 类比（C++ analogy）：`append` ≈ `v.push_back(x)`；`extend` ≈ `v.insert(v.end(), b.begin(), b.end())`。

| 代码 | 说明 |
|---|---|
| `a.append([2, 3])` | → `[1, [2, 3]]`，多 1 个元素 |
| `a.extend([2, 3])` | → `[1, 2, 3]`，多 2 个元素 |
| `all_movies.extend(page_data)` | 每页结果合进一个平的列表（flat list） |

- **为什么 `all_movies` 用 extend**：没人关心电影在哪一页，不需要外面那层"页"的包装；而且后面 `for movie in all_movies` 要求每项都是电影 dict，用 append 会变成 list 套 list，`movie["year"]` 报错（TypeError），**只有一页也一样**。

**⚠ 坑：extend 会遍历（iterate）参数，悄悄拆开，不报错**

| 代码 | 说明 |
|---|---|
| `t.extend("Movie A")` | → `["M", "o", "v", ...]`，str 拆成单个字符 |
| `t.extend({"Title": "A"})` | → `["Title"]`，dict 只剩 key |

## 2. `params` 与服务器端过滤（server-side filtering）（第 1 块）

- `params` <small>/pəˈræmz/，口头可说 parameters</small> 是字典（dict <small>/dɪkt/，口头常说 dictionary</small>），requests 自动拼成查询参数（query parameters）：`{"page": 1}` → `url?page=1`。
- 支持哪些参数由服务器决定，看 API 文档（API documentation）；不支持的参数通常被静默忽略（silently ignored），不报错。
- 题目只给了 `page`，没有完整文档 → 假设不支持 `year` 过滤，客户端自己过滤（client-side filtering）；文档写了支持 → 用服务器端过滤，传回的数据更少。

**面试表述（interview line）：**
> The problem only exposes a `page` parameter, and there's no full API documentation, so I'm assuming the server doesn't support filtering by year.<br>
> <small>题目只给了 page 参数，也没有完整的 API 文档，所以我假设服务器不支持按年份过滤。</small>
>
> Unsupported parameters are usually silently ignored, so I'll fetch all pages and filter on the client side.<br>
> <small>不支持的参数通常会被静默忽略，所以我会拿回所有页，在客户端过滤。</small>
>
> If the docs said the API supports a `year` parameter, I'd push the filtering to the server side instead, so less data comes back.<br>
> <small>如果文档写了支持 year 参数，我会改成服务器端过滤，这样传回的数据更少。</small>

## 3. Response 对象与 `.json()`（第 1 块）

- `requests.get()` 返回 **Response 对象**（Response object），不是 dict/list；服务器传回的是 JSON <small>/ˈdʒeɪsən/，像 "jay-son"</small> 格式的文字（text）。
- `.status_code`、`.text` 是**属性**（attribute），不加括号；`.json()` 是**方法**（method），要加括号，把 JSON 文字解析（parse）成 Python 数据：`{}` → dict，`[]` → list。
- `.text` 和 `.json()` 内容相同，类型不同：`.text` 是一整串 str，不能 `["data"]` 取值；解析成 dict 后才能按 key 取值。
- `.json()` 是 requests 专属；标准库对应写法是 `json.loads(text)`。每一步先确认手上是什么类型，再取值。

| 代码 | 说明 |
|---|---|
| `body = response.json()` | dict |
| `body["data"]` | list，每项是一部电影的 dict |
| `body["total_pages"]` | int |

## 4. `range` 与 `raise_for_status()`（第 2 块）

- `range(a, b)` 包含 a、不包含 b（左闭右开）；第 1 页已取，剩下的页用 `range(2, total_pages + 1)`，`+1` 才能取到最后一页。
- `raise_for_status()`：状态码是 4xx/5xx 时抛出异常（raise an exception，`HTTPError`），程序停下；200 就什么都不做。
- 循环体和第 1 块相同：`get` → `raise_for_status()` → `.json()` → `extend(body["data"])`。

| 代码 | 说明 |
|---|---|
| `range(2, 3 + 1)` | → 2, 3 |
| `for page in range(2, total_pages + 1):` | 从第 2 页取到最后一页 |

## 5. 过滤：`for` 遍历 + `append`（第 3 块）

- `for movie in all_movies`：遍历（iterate）list，`movie` 就是每一项，即一部电影的 dict；用 `movie["year"]` 按 key 取值（key 名以示例 JSON 为准，jsonmock 里是 `"Year"`）。
- 符合条件就 `append(movie)`，把整部电影当 1 个元素加入。不能用 `extend`：对 dict 用 extend **不报错**，但只会加入它的 key（键），如 `"title"`、`"year"`，是静默的错误（silent bug）。
- 注意类型：`"2010"`（str）≠ `2010`（int），比较前先确认 year 是什么类型。

| 代码 | 说明 |
|---|---|
| `matched.append(movie)` | → `[{...}]`，整部电影 |
| `matched.extend(movie)` | → `["title", "year", ...]`，只有 key |

## 6. `sorted()`、`key`、`lambda`（第 4 块）

- `sorted(列表, key=函数, reverse=...)` 返回**新列表**（new list）；默认升序（ascending <small>/əˈsɛndɪŋ/</small>），`reverse=True` 为降序（descending <small>/dɪˈsɛndɪŋ/</small>）。原地排序用 `list.sort()`。
- dict 之间不能直接比较，所以要给排序标准：`key` 必须是**函数**（function），不能是一个值，因为每一项都要算出自己的值（如 `key=len`、lambda 都行）；sorted 对每一项调用一次，把这一项作为**第一个参数**传入，用返回值来比较。
- `lambda m: m["rating"]` 是匿名函数（anonymous function），等价于 `def f(m): return m["rating"]`；参数名随便起，sorted 只按位置传值。

| 代码 | 说明 |
|---|---|
| `sorted(matched,` | 要排的列表 |
| `key=lambda movie: movie["rating"],` | 每部电影按评分比较 |
| `reverse=True)` | 从高到低 |

## 7. 只取标题（第 5 块）

- `matched` 已按评分降序排好；题目只要标题，所以遍历每部电影，用 `movie["title"]` 取出 str，`append` 进 `titles`，最后 `return titles`。
- 每次加一个 str，用 `append`；用 extend 会拆成单个字符（见第 1 条）。

| 代码 | 说明 |
|---|---|
| `for movie in matched:` | 每项是一部电影的 dict |
| `titles.append(movie["title"])` | 加入一个标题字符串 |

## 8. 例题 1 完整解法：`get_top_movies(year)`

- 题目：分页电影接口，按年份筛选，按评分从高到低排序，只返回标题。每部电影：`{"title": ..., "year": 2010, "rating": 7.5}`。
- 五块：取第 1 页 → 循环取剩下的页 → 按年份筛 → 按评分排 → 只取标题。`# ↑` 行是你问过的点，括号里是对应条目。

```python
import requests

URL = "https://api.example.com/movies"

def get_top_movies(year):
    # 第 1 块：取第 1 页
    response = requests.get(URL, params={"page": 1})
    # ↑ params 是 dict，自动拼成 ?page=1（第 2 条）
    response.raise_for_status()
    # ↑ 状态码 4xx/5xx 就抛出异常（第 4、16 条）
    body = response.json()
    # ↑ Response 对象 → .json() 解析成 dict（第 3 条）
    all_movies = []
    all_movies.extend(body["data"])
    # ↑ data 是 list，extend 拆开放，得到平的列表（第 1 条）
    total_pages = body["total_pages"]

    # 第 2 块：翻剩下的页
    for page in range(2, total_pages + 1):
    # ↑ range 不含结尾，+1 才取到最后一页；只有 1 页时循环不跑（第 4 条）
        response = requests.get(URL, params={"page": page})
        response.raise_for_status()
        body = response.json()
        all_movies.extend(body["data"])

    # 第 3 块：按年份筛
    matched = []
    for movie in all_movies:
        if movie["year"] == year:
        # ↑ movie 是一部电影的 dict；注意 year 是 int 还是 str（第 5 条）
            matched.append(movie)
            # ↑ 加一整部电影用 append，不用 extend（第 5 条）

    # 第 4 块：按评分从高到低
    matched = sorted(matched, key=lambda m: m["rating"], reverse=True)
    # ↑ key 必须是函数，sorted 把每一项传给 m；reverse=True 降序（第 6 条）

    # 第 5 块：只要标题
    titles = []
    for movie in matched:
        titles.append(movie["title"])
        # ↑ 加一个 str 用 append；extend 会拆成单个字符（第 1、7 条）
    return titles
    # ↑ 没有符合的电影就返回 []
```

# 例题 2：`get_titles(substr, min_year)`

## 9. 比较运算符（comparison operators）

- 条件从"等于"变成"大于等于"，不用另加判断，只把 `==` 换成 `>=`。
- `==` 等于（一个 `=` 是赋值 assignment）；`!=` 不等于；`>` `<` 大于、小于；`>=` `<=` 大于等于、小于等于。
- 忘了语法可以问 AI 助手：它回答语法（syntax），不给整题答案。

| 代码 | 说明 |
|---|---|
| `if movie["Year"] == year:` | 年份等于 |
| `if movie["Year"] >= year:` | 年份大于等于，只改这一处 |

**问 AI 的句型：**
> What's the Python syntax to check if a value is greater than or equal to another?<br>
> <small>Python 里判断一个值是否大于等于另一个值，怎么写？</small>

## 10. 什么时候过滤：全部取回后 vs 每页就过滤（第 2–3 块）

- 先全部取回再过滤：代码分块清楚，好读好调试，但所有电影都存在内存（memory）里。
- 每页取回就过滤：只存符合条件的，省内存。两者耗时差不多，慢在网络请求。
- 这是设计取舍（trade-off），直接说给面试官听，不用问 AI。

**面试表述（interview line）：**
> The data here is small, so I'll fetch everything first and then filter, which keeps the code simple.<br>
> <small>这里数据量小，我先全部取回再过滤，代码更简单。</small>
>
> If the dataset were large, I'd filter each page as it comes in, so I only keep the matches in memory.<br>
> <small>如果数据量很大，我会每取一页就过滤，内存里只保留符合条件的。</small>

## 11. 字符串排序：字典序与大小写

- 字符串按**字典序**（lexicographic order <small>/ˌlɛksɪkəˈɡræfɪk/，"lex-i-co-GRAF-ic"，口头可说 alphabetical order</small>）比较：先比第 1 个字符，相同再比第 2 个，依此类推；前面全相同时，短的排前面。不只看首字母。
- 每个字符对应一个 Unicode <small>/ˈjuːnɪkoʊd/，"YOU-ni-code"</small> 码位（code point，`ord()` 可查）：大写 A–Z 是 65–90，小写 a–z 是 97–122，所以**大写全部排在小写前面**。忽略大小写用 `key=str.lower`。
- 按标题字母顺序（alphabetical <small>/ˌælfəˈbɛtɪkəl/，"al-fa-BET-i-cal"</small>）排：排电影 dict 要 `key=lambda m: m["Title"]`；先取出标题再排，直接 `sorted(titles)`，不用 key。key 返回数字就比大小，返回字符串就按字典序比。

| 代码 | 说明 |
|---|---|
| `sorted(["apple", "Zoo"])` | → `['Zoo', 'apple']`，大写在前 |
| `sorted(["apple", "Zoo"], key=str.lower)` | → `['apple', 'Zoo']`，忽略大小写 |
| `"Spiderman 5" < "Spiderman"` | False，前缀相同，短的排前 |

## 12. 例题 2 完整解法：`get_titles(substr, min_year)`（以例题 1 为底）

- 结构和例题 1 一样（取第 1 页 → 循环取剩下的页 → 过滤 → 排序 → 取标题）；标 `# ★` 的行是和例题 1 不同的地方。
- 排序选了"先取标题再排序"，所以不用 key、不用 reverse。

```python
import requests

URL = "https://jsonmock.hackerrank.com/api/movies/search/"

def get_titles(substr, min_year):
    # ↑ ★ 多一个参数 substr
    response = requests.get(URL, params={"Title": substr, "page": 1})
    # ↑ ★ params 多了 "Title"
    response.raise_for_status()
    body = response.json()
    all_movies = []
    all_movies.extend(body["data"])
    total_pages = body["total_pages"]

    for page in range(2, total_pages + 1):
        response = requests.get(URL, params={"Title": substr, "page": page})
        # ↑ ★ 同上
        response.raise_for_status()
        all_movies.extend(response.json()["data"])

    titles = []
    for movie in all_movies:
        if movie["Year"] >= min_year:
        # ↑ ★ == 换成 >=
            titles.append(movie["Title"])
            # ↑ ★ 过滤时直接取标题

    return sorted(titles)
    # ↑ ★ 按字母升序：不用 key、不用 reverse
```

# 例题 3：`get_top_articles(author, limit)`

## 13. 两个排序标准：元组 key（tuple key）+ 切片（slicing）

- key 返回元组（tuple <small>/ˈtuːpəl/ "TOO-pul"，也有人读 /ˈtʌpəl/ "TUP-ul"</small>）`(第一标准, 第二标准)`：先比第一项，相同再比第二项（和字符串字典序同理）。默认从小到大。
- 一个降序、一个升序：**数字加负号**变降序，名字原样升序。**不能用 `reverse=True`**：它会把整个元组都反过来，评论数一样时名字也变成降序。
- 切片 `lst[:limit]`：取前 limit 个，下标（index）从 0 开始，取 0 到 limit-1。最后要 `return`，不是 print。

| 代码 | 说明 |
|---|---|
| `key=lambda a: (-a["comments"], a["name"])` | 评论数降序，一样时名字升序 |
| `sorted(...)[:limit]` | 只要前 limit 个 |

## 14. 引用（reference）与例题 3 完整解法：`get_top_articles(author, limit)`

- 列表里放的是**引用**，指向同一个对象：`for a in all_articles` 里改 `a["title"]`，原数据也跟着变。数字、字符串不可变（immutable），感觉不到；dict、list 可变（mutable），原地改会影响所有指向它的地方。
- 不想改原数据：往新列表里放一个**新 dict**，不去改旧的。
- 判断 None 用 `is None` / `is not None`，不用 `==`。`x or 0`：x 有值用 x，是 None 用 0。JSON 的 `null` 经 `.json()` 解析后就是 Python 的 `None`，意思相同。
- 返回值要不要防：题目提到的**必须写**；示例数据里看到的**写一行防住**；只是担心的**只说不写**（25 分钟，别让校验盖住主逻辑）。

```python
import requests

URL = "https://jsonmock.hackerrank.com/api/articles"

def get_top_articles(author, limit):
    response = requests.get(URL, params={"author": author, "page": 1})
    # ↑ 接口支持 author 过滤
    response.raise_for_status()
    body = response.json()
    all_articles = []
    all_articles.extend(body["data"])
    for page in range(2, body["total_pages"] + 1):
        response = requests.get(URL, params={"author": author, "page": page})
        response.raise_for_status()
        all_articles.extend(response.json()["data"])

    articles = []
    # ↑ 新列表，不改原数据
    for a in all_articles:
        name = a["title"] if a["title"] is not None else a["story_title"]
        if name is None:
            continue
            # ↑ 两个都是 None：跳过
        comments = a["num_comments"] or 0
        # ↑ 防 None：num_comments 是 None 就当 0，否则 -None 会报错（TypeError）
        articles.append({"name": name, "comments": comments})
        # ↑ 放新 dict，不改旧 dict

    articles = sorted(articles, key=lambda a: (-a["comments"], a["name"]))
    # ↑ 评论降序，同数名字升序；不用 reverse
    titles = []
    for a in articles[:limit]:
    # ↑ 切片：只要前 limit 个
        titles.append(a["name"])
    return titles
    # ↑ return，不是 print
```

## 15. 例题 3 口述稿（talk-through script）

按你口述的顺序整理，一句英文，下面一行小字中文。

**1. 复述需求（restate the requirements）**
> So I need to fetch all of this author's articles across every page, then return the names of the top `limit` articles.<br>
> <small>我要取回这个作者所有页的文章，然后返回前 limit 篇的名字。</small>
>
> I don't need a counter. I'll sort everything first, and only take the first `limit` items at the end.<br>
> <small>不需要计数器，先全部排好序，最后只取前 limit 个。</small>

**2. 说出假设（state assumptions）**
> I'm assuming the API supports `author` as a query parameter, so the server filters by author for me.<br>
> <small>我假设这个接口支持用 author 作查询参数，由服务器帮我按作者过滤。</small>
>
> If it doesn't, I'd fetch all articles and filter by author on the client side. The rest of the code stays the same.<br>
> <small>如果不支持，我就取回全部文章，在客户端按作者过滤，其余代码不变。</small>

**3. 先看数据结构（check the data shape）**
> Each article is a simple dictionary: title, story title, author, and number of comments.<br>
> <small>每篇文章是一个简单的字典：title、story_title、author、num_comments。</small>

**4. 处理 None（handle the edge case）**
> Some articles have no title, so I'll normalize the name first: use `title`, fall back to `story_title`, and skip the article if both are None.<br>
> <small>有些文章没有 title，所以先统一文章名：用 title，没有就用 story_title，两个都是 None 就跳过。</small>
>
> I don't want to modify the original data, so I'll build a new list of small dictionaries with just the name and the comment count.<br>
> <small>我不想改原数据，所以新建一个列表，放只有名字和评论数的新字典。</small>

> I'm assuming `num_comments` is always an integer, but in case it's None, I'll treat it as zero so the sort doesn't break.<br>
> <small>我假设 num_comments 一定是整数，但万一是 None，就当成 0，这样排序不会出错。</small>
>
> Can `num_comments` ever be null?<br>
> <small>num_comments 有可能是空值吗？（面试官在场时可以直接问）</small>
>
> In production I'd validate the response more carefully, but for now I'll just guard against None.<br>
> <small>正式上线的代码我会更仔细地校验返回数据，这里先只防一下 None。</small>

**5. 排序（sort）**
> I'll sort with a tuple key: negative comment count first, so more comments come first, then the name in ascending order to break ties.<br>
> <small>用元组作 key：先放负的评论数，评论多的在前；评论数一样时按名字升序。</small>
>
> I'm not using `reverse=True`, because that would also flip the name order for ties.<br>
> <small>不用 reverse=True，因为它会把同评论数时的名字顺序也反过来。</small>

**6. 取前几个并返回（slice and return）**
> Then I'll slice the first `limit` items and return their names as a list.<br>
> <small>然后切片取前 limit 个，把它们的名字作为列表返回。</small>

**7. 测试（test）**
> Let me test a normal author, an author whose titles are None, and an author with no articles, which should return an empty list.<br>
> <small>我测一个普通作者、一个 title 为 None 的作者、一个没有文章的作者，最后这个应该返回空列表。</small>

# 通用知识点

## 16. `raise_for_status()` 与 `try` / `except`：一个抛错，一个接错

- `requests.get()` 遇到 404/500 **不会自己报错**，只返回带状态码的 Response。`raise_for_status()` 把"状态码不对"变成一个异常（exception）**抛出**（raise），程序停下并显示原因。
- `try` / `except` <small>/ɪkˈsɛpt/，不是 accept；Python 里没有 catch</small>：`try` 里出错就跳进 `except` **接住**，程序不崩。`except` 后写要接的错误类型，如 `requests.RequestException`；不要只写光秃秃的 `except:`，会把 bug 也吞掉。
- 面试时：代码里**只写 `raise_for_status()`**；`try/except` 和重试（retry）**只说不写**，除非题目或面试官要求。

| 代码 | 说明 |
|---|---|
| `try:` | 先试着跑下面的代码 |
| `    response.raise_for_status()` | 状态码出错就抛出异常 |
| `except requests.RequestException:` | 接住 requests 的错误 |
| `    return []` | 出错时返回空列表 |

**话术 1：自己决定（自己限时做、或想省时间）**
> I'll assume the API calls succeed for now. If they fail, `raise_for_status()` will raise an error. In production I'd add try/except and retries.<br>
> <small>我先假设接口调用都会成功。如果失败，raise_for_status() 会抛出错误。正式上线的代码我会加 try/except 和重试。</small>

**话术 2：问面试官（面试官在场）**
> Should I handle failed requests here, or can I assume the API is reliable?<br>
> <small>这里需要处理请求失败吗，还是可以假设接口是稳定的？</small>

## 17. 分组计数：`dict.get(key, 默认值)`（变化题）

- 先在循环前建一个空字典 `counts = {}` 当"计数纸"：key 是年份，value 是这一年数到几部。
- key 还不存在时，`counts[year]` 会报错（KeyError），所以不能直接 +1；`.get(year, 0)` 是**字典的方法**（method），有这个 key 就返回它的值，没有就返回默认值 0。
- 每遇到一部：取出当前数（没有就当 0）→ +1 → 存回去。
- `.get()` 只读不建；**新 key 是左边赋值 `counts[year] = ...` 建出来的**（读 `counts[year]` 报错，写 `counts[year] = 1` 就新建）。

| 代码 | 说明 |
|---|---|
| `counts = {}` | 循环前先建空字典 |
| `for movie in all_movies:` | 一部一部看 |
| `    counts[movie["Year"]] = counts.get(movie["Year"], 0) + 1` | 这一年的数 +1 |

## 18. 下标从 0 开始 + 范围"包括开头、不包括结尾"

- 下标（index）从 0 开始：第 1 个是 `lst[0]`，第 4 个是 `lst[3]`。
- `range` 和切片（slicing）都是左闭右开：`range(7, 9)` → 7, 8；`lst[a:b]` 取下标 a 到 b-1，正好 b − a 个；`lst[:n]` 正好前 n 个。
- 前面不写 = 从开头，后面不写 = 到结尾。切片超出长度不报错，有多少给多少（`lst[10]` 取单个会报 IndexError）。

| 代码 | 说明 |
|---|---|
| `lst = ["a", "b", "c", "d", "e"]` | 下标 0–4 |
| `lst[3:]` | → `['d', 'e']`，从下标 3 到最后 |
| `lst[:3]` | → `['a', 'b', 'c']`，正好 3 个 |
| `lst[:10]` | → 全部 5 个，不报错 |
