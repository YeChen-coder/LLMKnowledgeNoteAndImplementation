> English version of [Python_基础问答.md](../../ThomsonReutersInterviewPrep/Python_基础问答.md). Original notes are written in Chinese/English mix.

# Python Basics Q&A

## How to say symbols & terms

| Term | Meaning | Pronunciation |
|---|---|---|
| integer (`int`) | whole number | <small>/ˈɪntɪdʒər/, "IN-ti-jer", the g sounds like j</small> |
| syntax | grammar of the language | <small>/ˈsɪntæks/, "SIN-tax"</small> |


| Symbol | Meaning | English <small>IPA</small> |
|---|---|---|
| `[ ]` | square brackets | square brackets <small>/skwɛr ˈbrækɪts/</small>, usually just "brackets" when spoken |
| `{ }` | curly braces | curly braces <small>/ˈkɜːrli ˈbreɪsɪz/</small>, usually just "braces" when spoken |
| `( )` | round brackets | parentheses <small>/pəˈrɛnθəsiːz/</small>, usually "parens" <small>/pəˈrɛnz/</small> when spoken |
| `_` | underscore | underscore <small>/ˈʌndərskɔːr/</small> (joins words in Python names, e.g. `all_movies`) |
| `-` | hyphen / dash | hyphen <small>/ˈhaɪfən/</small>, also called dash (Python names **cannot** contain hyphens, only underscores) |
| `#` | hash (comment) | hash <small>/hæʃ/</small>, also called pound sign; in `# this is a comment`, everything after `#` on that line doesn't run |

# Example 1: `get_top_movies(year)` (the original problem from the main doc)

## 1. `append` vs `extend` (block 1)

- A list is an ordered, mutable sequence; it can hold any type and can be nested (nested list).
- Both add to the end: `append(x)` puts x in as **1 element**; `extend(x)` **unpacks** the iterable x and adds its items **one by one**.
- Which to use: `append` to add one element; `extend` to merge in another list.
- C++ analogy: `append` ≈ `v.push_back(x)`; `extend` ≈ `v.insert(v.end(), b.begin(), b.end())`.

| Code | Notes |
|---|---|
| `a.append([2, 3])` | → `[1, [2, 3]]`, 1 more element |
| `a.extend([2, 3])` | → `[1, 2, 3]`, 2 more elements |
| `all_movies.extend(page_data)` | merges each page's results into one flat list |

- **Why `all_movies` uses extend**: nobody cares which page a movie was on, so we don't need the outer "page" wrapper. Also, the later `for movie in all_movies` expects every item to be a movie dict; with append you'd get a list of lists and `movie["year"]` throws a TypeError, **even with only one page**.

**⚠ Pitfall: extend iterates over its argument and silently unpacks it, with no error**

| Code | Notes |
|---|---|
| `t.extend("Movie A")` | → `["M", "o", "v", ...]`, the str is split into single characters |
| `t.extend({"Title": "A"})` | → `["Title"]`, only the dict's keys remain |

## 2. `params` and server-side filtering (block 1)

- `params` <small>/pəˈræmz/, can say "parameters" out loud</small> is a dict <small>/dɪkt/, usually "dictionary" when spoken</small>; requests turns it into query parameters automatically: `{"page": 1}` → `url?page=1`.
- Which parameters are supported is up to the server; check the API documentation. Unsupported parameters are usually silently ignored, with no error.
- The problem only gives `page`, with no full docs → assume `year` filtering isn't supported and filter on the client side. If the docs say it's supported → filter on the server side, so less data comes back.

**Interview line:**
> The problem only exposes a `page` parameter, and there's no full API documentation, so I'm assuming the server doesn't support filtering by year.
>
> Unsupported parameters are usually silently ignored, so I'll fetch all pages and filter on the client side.
>
> If the docs said the API supports a `year` parameter, I'd push the filtering to the server side instead, so less data comes back.

## 3. The Response object and `.json()` (block 1)

- `requests.get()` returns a **Response object**, not a dict/list; what the server sends back is text in JSON <small>/ˈdʒeɪsən/, like "jay-son"</small> format.
- `.status_code` and `.text` are **attributes**, no parentheses; `.json()` is a **method**, so it needs parentheses. It parses the JSON text into Python data: `{}` → dict, `[]` → list.
- `.text` and `.json()` hold the same content in different types: `.text` is one long str, so you can't do `["data"]` on it; only after parsing into a dict can you look things up by key.
- `.json()` is specific to requests; the standard-library equivalent is `json.loads(text)`. At every step, first confirm what type you're holding, then index into it.

| Code | Notes |
|---|---|
| `body = response.json()` | dict |
| `body["data"]` | list, each item is one movie's dict |
| `body["total_pages"]` | int |

## 4. `range` and `raise_for_status()` (block 2)

- `range(a, b)` includes a and excludes b (half-open); page 1 is already fetched, so the rest are `range(2, total_pages + 1)`. The `+1` is what gets you the last page.
- `raise_for_status()`: on a 4xx/5xx status code it raises an exception (`HTTPError`) and the program stops; on 200 it does nothing.
- The loop body is the same as block 1: `get` → `raise_for_status()` → `.json()` → `extend(body["data"])`.

| Code | Notes |
|---|---|
| `range(2, 3 + 1)` | → 2, 3 |
| `for page in range(2, total_pages + 1):` | from page 2 to the last page |

## 5. Filtering: `for` loop + `append` (block 3)

- `for movie in all_movies`: iterates over the list; `movie` is each item, i.e. one movie's dict. Use `movie["year"]` to look up by key (go by the sample JSON for key names; in jsonmock it's `"Year"`).
- If it matches, `append(movie)` adds the whole movie as 1 element. Don't use `extend`: extend on a dict **doesn't error**, but only adds its keys, like `"title"` and `"year"`. That's a silent bug.
- Watch the types: `"2010"` (str) ≠ `2010` (int); check what type year is before comparing.

| Code | Notes |
|---|---|
| `matched.append(movie)` | → `[{...}]`, the whole movie |
| `matched.extend(movie)` | → `["title", "year", ...]`, keys only |

## 6. `sorted()`, `key`, `lambda` (block 4)

- `sorted(list, key=function, reverse=...)` returns a **new list**; ascending <small>/əˈsɛndɪŋ/</small> by default, `reverse=True` for descending <small>/dɪˈsɛndɪŋ/</small>. For in-place sorting, use `list.sort()`.
- Dicts can't be compared directly, so you have to give a sort criterion. `key` must be a **function**, not a value, because each item has to compute its own value (`key=len` or a lambda both work). sorted calls it once per item, passing the item as the **first argument**, and compares the return values.
- `lambda m: m["rating"]` is an anonymous function, equivalent to `def f(m): return m["rating"]`; name the parameter whatever you like, since sorted passes it by position.

| Code | Notes |
|---|---|
| `sorted(matched,` | the list to sort |
| `key=lambda movie: movie["rating"],` | compare each movie by rating |
| `reverse=True)` | high to low |

## 7. Take just the titles (block 5)

- `matched` is already sorted by rating, descending. The problem only wants titles, so loop over each movie, take the str with `movie["title"]`, `append` it to `titles`, and finally `return titles`.
- Adding one str at a time means `append`; extend would split it into single characters (see item 1).

| Code | Notes |
|---|---|
| `for movie in matched:` | each item is one movie's dict |
| `titles.append(movie["title"])` | adds one title string |

## 8. Example 1 full solution: `get_top_movies(year)`

- Problem: a paginated movie API; filter by year, sort by rating from high to low, return only titles. Each movie: `{"title": ..., "year": 2010, "rating": 7.5}`.
- Five blocks: fetch page 1 → loop over the remaining pages → filter by year → sort by rating → take titles. `# ↑` lines are points you asked about; the item number is in parentheses.

```python
import requests

URL = "https://api.example.com/movies"

def get_top_movies(year):
    # Block 1: fetch page 1
    response = requests.get(URL, params={"page": 1})
    # ↑ params is a dict, automatically becomes ?page=1 (item 2)
    response.raise_for_status()
    # ↑ raise an exception on a 4xx/5xx status code (items 4, 16)
    body = response.json()
    # ↑ Response object → .json() parses into a dict (item 3)
    all_movies = []
    all_movies.extend(body["data"])
    # ↑ data is a list; extend unpacks it into a flat list (item 1)
    total_pages = body["total_pages"]

    # Block 2: go through the remaining pages
    for page in range(2, total_pages + 1):
    # ↑ range excludes the end, +1 reaches the last page; with only 1 page the loop doesn't run (item 4)
        response = requests.get(URL, params={"page": page})
        response.raise_for_status()
        body = response.json()
        all_movies.extend(body["data"])

    # Block 3: filter by year
    matched = []
    for movie in all_movies:
        if movie["year"] == year:
        # ↑ movie is one movie's dict; check whether year is an int or a str (item 5)
            matched.append(movie)
            # ↑ adding a whole movie: append, not extend (item 5)

    # Block 4: sort by rating, high to low
    matched = sorted(matched, key=lambda m: m["rating"], reverse=True)
    # ↑ key must be a function; sorted passes each item as m; reverse=True for descending (item 6)

    # Block 5: titles only
    titles = []
    for movie in matched:
        titles.append(movie["title"])
        # ↑ adding one str: append; extend would split it into characters (items 1, 7)
    return titles
    # ↑ returns [] if no movie matches
```

# Example 2: `get_titles(substr, min_year)`

## 9. Comparison operators

- The condition changes from "equal to" to "greater than or equal to"; no extra check needed, just swap `==` for `>=`.
- `==` equal (a single `=` is assignment); `!=` not equal; `>` `<` greater than, less than; `>=` `<=` greater than or equal, less than or equal.
- If you forget the syntax, ask the AI assistant: it answers syntax questions without giving the whole solution.

| Code | Notes |
|---|---|
| `if movie["Year"] == year:` | year equals |
| `if movie["Year"] >= year:` | year greater than or equal; this is the only change |

**How to ask the AI:**
> What's the Python syntax to check if a value is greater than or equal to another?

## 10. When to filter: after fetching everything vs on each page (blocks 2–3)

- Fetch everything, then filter: the code splits into clear blocks and is easy to read and debug, but every movie sits in memory.
- Filter each page as it arrives: only keep matches, saving memory. Both take about the same time; the slow part is the network requests.
- This is a design trade-off; just explain it to the interviewer, no need to ask the AI.

**Interview line:**
> The data here is small, so I'll fetch everything first and then filter, which keeps the code simple.
>
> If the dataset were large, I'd filter each page as it comes in, so I only keep the matches in memory.

## 11. Sorting strings: lexicographic order and case

- Strings compare in **lexicographic order** <small>/ˌlɛksɪkəˈɡræfɪk/, "lex-i-co-GRAF-ic", can say "alphabetical order" out loud</small>: compare the 1st character, if equal compare the 2nd, and so on; if everything before matches, the shorter one comes first. It's not just the first letter.
- Each character maps to a Unicode <small>/ˈjuːnɪkoʊd/, "YOU-ni-code"</small> code point (check with `ord()`): uppercase A–Z are 65–90, lowercase a–z are 97–122, so **all uppercase letters sort before lowercase**. To ignore case, use `key=str.lower`.
- Sorting by title in alphabetical <small>/ˌælfəˈbɛtɪkəl/, "al-fa-BET-i-cal"</small> order: to sort movie dicts you need `key=lambda m: m["Title"]`; if you pull out the titles first, just `sorted(titles)`, no key. If key returns numbers it compares size; if it returns strings it compares lexicographically.

| Code | Notes |
|---|---|
| `sorted(["apple", "Zoo"])` | → `['Zoo', 'apple']`, uppercase first |
| `sorted(["apple", "Zoo"], key=str.lower)` | → `['apple', 'Zoo']`, case ignored |
| `"Spiderman 5" < "Spiderman"` | False; same prefix, the shorter one comes first |

## 12. Example 2 full solution: `get_titles(substr, min_year)` (built on Example 1)

- Same structure as Example 1 (fetch page 1 → loop over the remaining pages → filter → sort → take titles); lines marked `# ★` are what differs from Example 1.
- For sorting I chose "take the titles first, then sort", so no key and no reverse.

```python
import requests

URL = "https://jsonmock.hackerrank.com/api/movies/search/"

def get_titles(substr, min_year):
    # ↑ ★ one extra parameter: substr
    response = requests.get(URL, params={"Title": substr, "page": 1})
    # ↑ ★ params now includes "Title"
    response.raise_for_status()
    body = response.json()
    all_movies = []
    all_movies.extend(body["data"])
    total_pages = body["total_pages"]

    for page in range(2, total_pages + 1):
        response = requests.get(URL, params={"Title": substr, "page": page})
        # ↑ ★ same as above
        response.raise_for_status()
        all_movies.extend(response.json()["data"])

    titles = []
    for movie in all_movies:
        if movie["Year"] >= min_year:
        # ↑ ★ == changed to >=
            titles.append(movie["Title"])
            # ↑ ★ take the title directly while filtering

    return sorted(titles)
    # ↑ ★ alphabetical ascending: no key, no reverse
```

# Example 3: `get_top_articles(author, limit)`

## 13. Two sort criteria: tuple key + slicing

- key returns a tuple <small>/ˈtuːpəl/ "TOO-pul", some say /ˈtʌpəl/ "TUP-ul"</small> `(first criterion, second criterion)`: compare the first item, and if equal, the second (same idea as lexicographic string order). Smallest to largest by default.
- One descending, one ascending: **negate the number** to make it descending, leave the name as-is for ascending. **Don't use `reverse=True`**: it reverses the whole tuple, so names with equal comment counts also end up descending.
- Slicing `lst[:limit]`: takes the first limit items; indexes start at 0, so it takes 0 through limit-1. At the end you must `return`, not print.

| Code | Notes |
|---|---|
| `key=lambda a: (-a["comments"], a["name"])` | comments descending; ties by name ascending |
| `sorted(...)[:limit]` | only the first limit items |

## 14. References, and Example 3 full solution: `get_top_articles(author, limit)`

- A list holds **references** that point to the same objects: changing `a["title"]` inside `for a in all_articles` changes the original data too. Numbers and strings are immutable, so you don't notice; dicts and lists are mutable, so changing them in place affects everything that points to them.
- If you don't want to change the original data, put a **new dict** in a new list instead of modifying the old one.
- Check for None with `is None` / `is not None`, not `==`. `x or 0`: use x if it has a value, 0 if it's None. JSON `null` becomes Python `None` after `.json()` parsing; same meaning.
- Whether to guard return values: anything the problem mentions, you **must handle**; anything you see in the sample data, **guard with one line**; anything you're merely worried about, **mention it but don't code it** (it's 25 minutes; don't let validation bury the main logic).

```python
import requests

URL = "https://jsonmock.hackerrank.com/api/articles"

def get_top_articles(author, limit):
    response = requests.get(URL, params={"author": author, "page": 1})
    # ↑ the API supports filtering by author
    response.raise_for_status()
    body = response.json()
    all_articles = []
    all_articles.extend(body["data"])
    for page in range(2, body["total_pages"] + 1):
        response = requests.get(URL, params={"author": author, "page": page})
        response.raise_for_status()
        all_articles.extend(response.json()["data"])

    articles = []
    # ↑ new list; the original data is untouched
    for a in all_articles:
        name = a["title"] if a["title"] is not None else a["story_title"]
        if name is None:
            continue
            # ↑ both are None: skip
        comments = a["num_comments"] or 0
        # ↑ guard against None: treat a None num_comments as 0, otherwise -None throws a TypeError
        articles.append({"name": name, "comments": comments})
        # ↑ new dict; the old dict is untouched

    articles = sorted(articles, key=lambda a: (-a["comments"], a["name"]))
    # ↑ comments descending, ties by name ascending; no reverse
    titles = []
    for a in articles[:limit]:
    # ↑ slicing: only the first limit items
        titles.append(a["name"])
    return titles
    # ↑ return, not print
```

## 15. Example 3 talk-through script

Ordered the way you said it out loud, one line at a time.

**1. Restate the requirements**
> So I need to fetch all of this author's articles across every page, then return the names of the top `limit` articles.
>
> I don't need a counter. I'll sort everything first, and only take the first `limit` items at the end.

**2. State assumptions**
> I'm assuming the API supports `author` as a query parameter, so the server filters by author for me.
>
> If it doesn't, I'd fetch all articles and filter by author on the client side. The rest of the code stays the same.

**3. Check the data shape**
> Each article is a simple dictionary: title, story title, author, and number of comments.

**4. Handle the edge case (None)**
> Some articles have no title, so I'll normalize the name first: use `title`, fall back to `story_title`, and skip the article if both are None.
>
> I don't want to modify the original data, so I'll build a new list of small dictionaries with just the name and the comment count.

> I'm assuming `num_comments` is always an integer, but in case it's None, I'll treat it as zero so the sort doesn't break.
>
> Can `num_comments` ever be null?<br>
> <small>(Ask this directly if the interviewer is there.)</small>
>
> In production I'd validate the response more carefully, but for now I'll just guard against None.

**5. Sort**
> I'll sort with a tuple key: negative comment count first, so more comments come first, then the name in ascending order to break ties.
>
> I'm not using `reverse=True`, because that would also flip the name order for ties.

**6. Slice and return**
> Then I'll slice the first `limit` items and return their names as a list.

**7. Test**
> Let me test a normal author, an author whose titles are None, and an author with no articles, which should return an empty list.

# General concepts

## 16. `raise_for_status()` and `try` / `except`: one throws, one catches

- `requests.get()` **doesn't error on its own** for 404/500; it just returns a Response with that status code. `raise_for_status()` turns "bad status code" into an exception and **raises** it, so the program stops and shows why.
- `try` / `except` <small>/ɪkˈsɛpt/, not "accept"; Python has no catch</small>: if something inside `try` fails, it jumps into `except`, which **catches** it, and the program doesn't crash. After `except`, write the error type to catch, e.g. `requests.RequestException`; don't write a bare `except:`, which swallows bugs too.
- In the interview: **only write `raise_for_status()`** in the code; **mention but don't write** `try/except` and retries, unless the problem or the interviewer asks for them.

| Code | Notes |
|---|---|
| `try:` | try running the code below first |
| `    response.raise_for_status()` | raise an exception on an error status code |
| `except requests.RequestException:` | catch requests errors |
| `    return []` | return an empty list on error |

**Line 1: decide yourself (timed practice on your own, or to save time)**
> I'll assume the API calls succeed for now. If they fail, `raise_for_status()` will raise an error. In production I'd add try/except and retries.

**Line 2: ask the interviewer (when one is present)**
> Should I handle failed requests here, or can I assume the API is reliable?

## 17. Group counting: `dict.get(key, default)` (variant problem)

- Before the loop, create an empty dict `counts = {}` as a "tally sheet": the key is the year, the value is how many movies counted so far for that year.
- When the key doesn't exist yet, `counts[year]` throws a KeyError, so you can't just +1. `.get(year, 0)` is a **dict method**: if the key exists it returns its value, otherwise the default 0.
- For each movie: get the current count (0 if none) → +1 → store it back.
- `.get()` only reads, it never creates; **a new key is created by the assignment on the left, `counts[year] = ...`** (reading `counts[year]` errors, writing `counts[year] = 1` creates it).

| Code | Notes |
|---|---|
| `counts = {}` | create an empty dict before the loop |
| `for movie in all_movies:` | go through movies one by one |
| `    counts[movie["Year"]] = counts.get(movie["Year"], 0) + 1` | +1 for this year's count |

## 18. Indexes start at 0 + ranges "include the start, exclude the end"

- Indexes start at 0: the 1st item is `lst[0]`, the 4th is `lst[3]`.
- `range` and slicing are both half-open: `range(7, 9)` → 7, 8; `lst[a:b]` takes indexes a through b-1, exactly b − a items; `lst[:n]` is exactly the first n.
- Leave out the start = from the beginning; leave out the end = to the end. Slicing past the length doesn't error, it gives you whatever is there (indexing a single item like `lst[10]` throws an IndexError).

| Code | Notes |
|---|---|
| `lst = ["a", "b", "c", "d", "e"]` | indexes 0–4 |
| `lst[3:]` | → `['d', 'e']`, from index 3 to the end |
| `lst[:3]` | → `['a', 'b', 'c']`, exactly 3 |
| `lst[:10]` | → all 5, no error |
