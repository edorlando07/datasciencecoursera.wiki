###The code below is basic weather data from the wunderground API.  

It pulls one city's current 10 day forecast.  

    import urllib2
    import json  

The url below includes an API key that is unique (cb8d75#########).

    f = urllib2.urlopen('http://api.wunderground.com/api/cb8d75#########/forecast10day/q/IL/Chicago.json')
    json_string = f.read()

    parsed_json = json.loads(json_string)

    day00 = parsed_json['forecast']['txt_forecast']['forecastday'][0]['title']
    forecast00 = parsed_json['forecast']['txt_forecast']['forecastday'][0]['fcttext']


    print str(day00) + "'s forecast is: " + str(forecast00)
    print

    f.close()
