# HELP
## $ python .\covid19-datakit.py -h

covid19-datakit

* -i inputfile
* -o outputfile
* -c country
* -m mode
* -g recover

# Visualization modes

## -m xx

* ac : actual case: daily new cases curve
* sr : daily sum of cases
* gc : actual cases incl. estimated recovery rate: this is a simulation
* gs : daily sum of cases incl. estimated recovery rate: this is simulation
* me : my model: switch to your own model
* t2 : test plot 

## Example command

## $ python .\covid19-datakit.py -i .\data\new_cases.csv -c Italy -o test.png -m gs -g ‘0.8’

[![N|](https://vuongblog.files.wordpress.com/2020/06/kit_italy_example.png) Data analysis example for Italy 
