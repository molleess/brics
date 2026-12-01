# BRICs

A planner for Golden Gate / MoClo assembly. Put the parts on a bench in the order you
want them and it works out the reactions, the domestication primers, the checks and the
finished plasmid, by digesting the real sequences rather than looking the answer up.

**The site is at the GitHub Pages URL for this repository.**

This repository holds the published website only:

```
index.html              the page (logo and the audio clip are embedded in it)
logo.png                favicon, and the source the embedded mark is made from
brick-by-brick.mp3      source for the embedded clip
downloads/              what the buttons hand out
  BRICs.html            the whole program, one file, any OS
  BRICs.dmg             the macOS app, Apple Silicon
  BRICs-Setup.exe       the Windows installer
  BRICs.zip             all three plus a read-me, as one attachment
```

The program itself is built elsewhere; `downloads/` is refreshed from that build.

BRICs is in beta. Part sequences are mostly native sequences from public records rather
than domesticated MoClo parts, and the planner flags the internal sites a real Level 0
part would have had removed. Check anything you are about to order against your own maps.
Every sequence, fusion site, acceptor and enzyme in the program is editable.

Built-in sequences come from the MoClo Tool Kit (Addgene kit 1000000044, deposited by
Sylvestre Marillonnet) and the MoClo Plant Parts kit (Addgene kit 1000000047, Patron et
al.). Level 2 position overhangs are read from Weber et al. 2011. Not affiliated with
Addgene or with the depositors of either kit.
