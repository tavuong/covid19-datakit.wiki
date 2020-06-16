# MODE
## mode 1-6: Visualization for one country

WORLD Prediction

$ python .\covid19-VuongSimulator.py -c ‘World’ -o test.png -m ta -n .\data\new_cases.csv -d .\data\new_deaths.csv -g ‘0.98’ -r ‘14’ -t ‘7’ -s ‘6’
---
Australia

python .\covid19-VuongSimulator.py -c 'Australia' -o test.png -n .\data\new_cases.csv -d .\data\new_deaths.csv -g '0.98' -r '14' -t '7' -s '6'
---
## mode 71-76: Visualization for Multi countries

The list of countries is in ./data/vmodel_testlist.csv

Edit it

## $ python .\covid19-VuongSimulator.py -c ‘World’ -o test.png -m ta -n .\data\new_cases.csv -d .\data\new_deaths.csv -g ‘0.98’ -r ‘14’ -t ‘7’ -s ‘8’
---
-c 'World' is a dummy. But don't take the wrong country Name. It could be a fault!
-g ‘0.98’ is dummy by modus 6-8

## $ python .\covid19-VuongSimulator.py -c ‘World’ -o test.png -n .\data\new_cases.csv -d .\data\new_deaths.csv -g ‘0.98’ -r ‘14’ -t ‘7’ -s ‘76’

