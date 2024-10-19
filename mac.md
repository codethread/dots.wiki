# MacOS

Can steal cool stuff from [nix-darwin](https://daiderd.com/nix-darwin/manual/index.html) to make config more declarative

## keymaps
https://www.kaufmann.no/roland/dvorak/macosx.html

remap the weird key `~/Library/KeyBindings/DefaultKeyBinding.dict`
```
{
  "§" = ("insertText:", "#");
}
```

## magnet
![image](https://user-images.githubusercontent.com/10004500/208634398-ce1b003e-0891-4941-897d-16e37f12db58.png)

## macos
![image](https://user-images.githubusercontent.com/10004500/208634637-436a7561-bb5e-44d3-9d85-11b521286628.png)

## dump sound issue
https://developer.apple.com/forums/thread/132423?page=15
maybe https://github.com/bitgapp/eqMac
```
cd /Library/Preferences/Audio
sudo rm com.apple.audio.*
```