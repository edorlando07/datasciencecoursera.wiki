    import urllib2
    import json  

The data is written to a weatherfile.txt file that is located in the same folder that the python code is in.  

    f2 = open("weatherfile.txt","w")  

Your own api_key is needed in order to run the code.  It can be retrieved by going to https://www.wunderground.com | Weather API.  

    api_key = "cb8d75#########"

There is a list of the 10 day forecast listed in the json file. The nested loop listed below includes this day_range.

    day_range = range(10)  

The free version allows up to 10 queries per minute.  Below is a city_urls list that will be used to loop through the various cities listed.


    city_urls = [
            "http://api.wunderground.com/api/" + api_key + "/forecast10day/q/IL/Chicago.json",
            "http://api.wunderground.com/api/" + api_key + "/forecast10day/q/TN/Nashville.json"
            ]  

The code below sets up the various titles (pipe delimited) that will be printed in the weather.txt file.  
    
    titles = "state|city|pretty_n|epoch_n|year_n|month_n|day_n|period_n|high_n|low_n|conditions_n|qpf_allday_n|
             snow_allday_n|avewind_n|avehumidity_n" + "\n"

    print titles
    f2.write(titles)  

The first for loop below will do the following:  Select the first url in city_urls | parse out the state and the city text in the url.  Those variables are then used in the data file.  

    for url_ in city_urls:

        state_beg = "/q/"
        city_end = ".json"

        state_beg_int = url_.find(state_beg) + 3
        state_end_int = url_.find(state_beg) + 5

        city_beg_int = url_.find(state_beg) + 6
        city_end_int = url_.find(city_end)  


The code below opens up the urls in the city_urls list (one at a time) | converts it into a json_string so that it can be read and parsed.  

        f = urllib2.urlopen(url_)
        json_string = f.read()
        parsed_json = json.loads(json_string)  

The nested loop below goes through the list of the 10 days listed in the 10 day forecast.  Some of the variables listed for each day include temperature, dates, rain percipitation, etc.

        for date_n in day_range:
            pretty_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['date']['pretty']
            epoch_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['date']['epoch']
            year_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['date']['year']
            month_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['date']['month']
            day_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['date']['day']
            period_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['period']
            high_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['high']['fahrenheit']
            low_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['low']['fahrenheit']
            conditions_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['conditions']
            qpf_allday_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['qpf_allday']['in']
            snow_allday_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['snow_allday']['in']
            avewind_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['avewind']['mph']
            avehumidity_n = parsed_json['forecast']['simpleforecast']['forecastday'][date_n]['avehumidity']  

The code below concatenates all the variables listed above into one line for each day for each city (pipe delimited).  

            data_line = str(url_[state_beg_int:state_end_int]) +"|" + str(url_[city_beg_int:city_end_int]) + "|" +  
                        str(pretty_n) + "|" + str(epoch_n) + "|" + str(year_n) + "|" + str(month_n) + "|" + str(day_n) +  
                        "|" + str(period_n) + "|" + str(high_n) + "|" + str(low_n) + "|" + str(conditions_n) + "|" + 
                        str(qpf_allday_n) + "|" + str(snow_allday_n) + "|" + str(avewind_n) + "|" + str(avehumidity_n) + 
                        "\n"
        
            print data_line
            f2.writelines(data_line)  

Close the API connection and the txt file that was open.  

    f.close() 
    f2.close() 
