# RRO for Mac Homebrew testing plan

## blow away any existing R's on your system
```
sudo rm -rf /Library/Frameworks/R.framework
sudo rm -rf /Library/Frameworks/RRO.framework
sudo rm -rf /usr/bin/R
sudo rm -rf /usr/local/bin/R
```

## install Hombrew
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## install RRO via private testing formula
```
brew install https://github.com/RevolutionAnalytics/RRO/blob/RRO-dev/OSX/homebrew/rro.rb
```

## launch RRO
`/usr/local/bin/R`

```
source(url("http://r.research.att.com/benchmarks/R-benchmark-25.R"))
})
```
