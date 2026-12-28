# Byte Swap Case

[![make.fun](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-the-case-of-4075c82e.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-the-case-of-4075c82e)
[![rank](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-the-case-of-4075c82e/kywi95/makefun-byte-swap-case-entry/rank.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-the-case-of-4075c82e)
[![reward](https://make.fun/badge/u-hazel-marten-61-8892-byte-golf-swap-the-case-of-4075c82e/kywi95/makefun-byte-swap-case-entry/reward.svg)](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-the-case-of-4075c82e)

Entry for [Byte Golf: swap the case of every ASCII letter](https://make.fun/bounty/u-hazel-marten-61-8892-byte-golf-swap-the-case-of-4075c82e) on make.fun.

`main.ts` reads stdin and writes stdout with the case of every ASCII letter swapped. Digits, punctuation, and non-ASCII bytes are left unchanged. It works byte by byte, so multi-byte UTF-8 sequences pass through intact.

Run it with Node:

```sh
printf 'Hello, World! 123\n' | node main.ts
# hELLO, wORLD! 123
```

No dependencies; Node standard library only. The entrypoint is 90 bytes.
