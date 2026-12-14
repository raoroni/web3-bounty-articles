' ')`?* No.

    *   *Wait, `j=eval(l)` is enough if we trust the input doesn't have trailing spaces that break `eval` (it doesn't).*
        Actually, `eval()` handles leading/trailing whitespace. So `if l.strip():j=eval(l)` is safe.
        Even shorter: `for l in open(...):`
        ` if l.strip():`
        `  ...`
        Can we do `for l in open(...) if l.strip():`? No, that's not valid Python.
        But `for l in filter(None,open(...)):`? No.

    *   *Let's try to use a single `open` for