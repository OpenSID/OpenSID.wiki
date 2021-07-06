
## Perbaikan Error/Bugs

1. Gunakan branch `bug-fix`
1. Obfuscate 'bug-fix' ke branch `rilis-bug-fix`
1. Beri tag pada branch `rilis-bug-fix` dengan nama tag `v[versi]-premium-rev[nn], di mana [nn] adalah nomor urut dua digit 01, 02, dstnya. Contoh tag `v21.07-premium-rev01`.
1. Merge `bug-fix` ke branch `rilis-dev`
1. Obfuscate `rilis-dev` ke branch `beta`
1. Beri tag pada branch `beta` dengan nama tag `v[versi]-premium-beta[nn], di mana [nn] adalah nomor urut dua digit 01, 02, dstnya. Contoh tag `v21.07-premium-beta02`.


## Fitur baru

1. Gunakan branch `rilis-dev`
1. Obfuscate ke branch `beta`
1. Beri tag pada branch `beta` dengan nama tag `v[versi]-premium-beta[nn], di mana [nn] adalah nomor urut dua digit 01, 02, dstnya. Contoh tag `v21.07-premium-beta02`.
