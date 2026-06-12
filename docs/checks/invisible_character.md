# Invisible character

Detects if a line contains invisible characters (such as non-breaking space, soft hyphen, zero-width space, and other non-ASCII whitespace):

```env
❌ Wrong
FOO=<Non-breaking space>BAR

❌ Wrong
QWERTY=ba<Non-breaking space>r

❌ Wrong
FOO<Zero-width space>=BAR

✅ Correct
FOO=BAR

✅ Correct
FOO=hello world!

✅ Correct
FOO=héllo
```
