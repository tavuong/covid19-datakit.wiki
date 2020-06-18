# HELP
## $ python .\covid19-Vuongsimulator.py -h

covid19-datakit

* -n new cases / confirmed cases / cvs-inputfile
* -d deaths  / cvs-inputfile
* -o outputfile
* -c country
* -g recovery factor
* -t Incubation period (tau) 
* -s switch for multiuser

# Visualization for "one Country" 

## -s 'MX'

* 1  : Normalized estimated R- Factor -Normalized confirmed cases
* 2  : confirmed - deaths
* 3  : confirmed - deaths - recovery with fix factor (g) - active Infection
* 4  : confirmed - deaths - V Algoirth: active Infection
* 5  : confirmed - deaths - V Algoirth: prediction Infection / active Infection 
* 6  : confirmed - deaths - V ALgorith: recovery / prediction Infection / active Infection 
 
# Visualization for multicountry 
## country list ./data/vmodel_testlist.csv
## -s '7X'

* 71 : dailly confirmed Cases
* 72 : accumulated confirmed Cases
* 73 : active Infections by fix recovry factor (for example -g '0.9')
* 74 : Normalized active Infection by fix recovry factor (for example -g '0.9')
* 75 : V Algorith:  active Infections 
* 76 : V Algorith: normalized active Infections 

## Example command

## python .\covid19-VuongSimulator.py -c 'World' -o test.png -n .\data\new_cases.csv -d .\data\new_deaths.csv -g '0.98' -r '14' -t '7' -s '76'
![Example Test](https://vuongblog.files.wordpress.com/2020/06/kit_simulator_example1-.png)