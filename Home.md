# Installing giza via your package manager

### Linux
```
sudo apt-get install giza
```

### Mac OS (MacPorts)
```
sudo port install giza
```

### Mac OS (Homebrew)
```
brew tap danieljprice/giza
brew install giza
```

# Installing giza from source

### If you have admin permissions
```
git clone https://github.com/danieljprice/giza.git
make
sudo make install
```

### If you don't have admin permissions
```
git clone https://github.com/danieljprice/giza.git
./configure --prefix=${HOME}
make
make install
```