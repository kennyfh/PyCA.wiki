In this section we show some typical problems and their solution. If you have any other problems that are not listed, you can ask in the [issues section](https://github.com/kennyfh/PyCA/issues).

# Problem 1: Problem running the program on Linux

When you try to install tkinter in Linux and you got the following error:

![image](https://user-images.githubusercontent.com/29632781/213311683-c78d6694-b28c-4b88-9c35-4ee6b9e56d13.png)

This means that you do not have tcl installed on your computer.
So to fix this try to install tcl on your computer

## Arch Linux and derivatives (Manjaro, Endeavour,etc)
```
sudo pacman -S tk
```
## Debian and derivates (Ubuntu, Mint,etc)
```
sudo apt install python3-tk
```

## Fedora-based
```
sudo dnf install python3-tkinter
```

## For RHEL, CentOS, Oracle Linux

```
sudo yum install -y tkinter tk-devel
```