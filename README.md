# A tiny programming language in Python with Lark

<p align="center"><img src="docs/demo.webp" alt="Code typed into the editor and run, with the syntax tree and the answer appearing beside it" width="100%"></p>

Every programming language starts as somebody saying "how hard can it be?"

This is mine. It is small enough to learn in one minute, and it shows you what happens inside while it runs your code.

![The web editor running a program, with the four stages and the syntax tree](docs/editor.png)

## Learn it in one minute

```text
print "Hello, Ahmedabad"
price = 40
qty = 6
mul price qty
mod 17 5
print price
```

```text
Hello, Ahmedabad
price = 40
qty = 6
240
2
40
```

You now know the language. Here is all of it:

| Statement | Does |
|---|---|
| `print "text"` | shows text |
| `print x` | shows a variable |
| `x = 5` | stores a number, or copies a variable |
| `add a b` | adds |
| `mul a b` | multiplies |
| `div a b` | divides, and refuses to divide by zero |
| `mod a b` | gives the remainder |

The operator comes first, as in Lisp. `a` and `b` can be whole numbers or variables.

## What happens when you press Execute

```mermaid
flowchart LR
    A["mul price qty"] --> B["Tokens<br/>mul · price · qty"] --> C["Syntax tree<br/>mul_stmt"] --> D["Look up variables<br/>40 and 6"] --> E["240"]
```

The page plays these stages as an animation and draws the tree. The grammar is about fifteen lines in [`app.py`](app.py), parsed by [Lark](https://github.com/lark-parser/lark). Flask connects the two.

## Run it

```bash
pip install -r requirements.txt
python app.py
```

Open <http://127.0.0.1:5000>.

Or skip the page:

```bash
curl -X POST http://127.0.0.1:5000/execute \
  -H "Content-Type: application/json" \
  -d '{"code": "x = 6\nmul x 7"}'
```

```json
{"error": "", "output": "x = 6\n42"}
```

## Your turn

Good first changes, easiest first:

1. Add `sub a b`. It takes one grammar line and one three-line method.
2. Allow decimals such as `3.5`.
3. Add `if`, and find out why everyone says that is where it gets interesting.

Apache 2.0 licensed. Made by [Yash Oza](https://yash-oza.vercel.app). [Project page](https://yash-oza.vercel.app/projects/custom-language/).
