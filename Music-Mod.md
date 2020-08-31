# Music Mod
This mod replaces original music with covers from KGB Projekt


## Prerequisites
For now only Linux is supported
```bash
pip3 install youtube-dl pywave pillow
```

## Patching

1. Unpack original a.blb
```bash
python3 pyBLB.py -c a.blb
```

2. Patch files
```bash
python3 music_mod.py
```

3. Pack files
```bash
python3 pyBLB.py -i a_mod.blb
```

4. Test - Replace original file with modded one