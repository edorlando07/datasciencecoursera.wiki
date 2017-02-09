###The code below lists today's forecast for multiple cities.

    import urllib2
    import json
    import datetime  

Below is city_urls that is a list of all the various city urls.  
This list will be looped through to provide various city weather stats.

    city_urls = [
                'http://api.wunderground.com/api/cb8d759046b51108/geolookup/conditions/q/IL/Chicago.json',
                'http://api.wunderground.com/api/cb8d759046b51108/geolookup/conditions/q/IN/Indianapolis.json',
                'http://api.wunderground.com/api/cb8d759046b51108/geolookup/conditions/q/TN/Nashville.json',
                'http://api.wunderground.com/api/cb8d759046b51108/geolookup/conditions/q/TX/Austin.json',
                'http://api.wunderground.com/api/cb8d759046b51108/geolookup/conditions/q/TX/Houston.json',
                'http://api.wunderground.com/api/cb8d759046b51108/geolookup/conditions/q/CO/Denver.json'
                ]

    print   "Location|" + "Temperature|" + "Feels like|" + "Weather|" + "Wind in mph|" + "Precip Today Inches|" + "Date"

    for url_ in city_urls:
        f = urllib2.urlopen(url_)
        json_string = f.read()

        parsed_json = json.loads(json_string)

        location = parsed_json['location']['city']
        temp_f = parsed_json['current_observation']['temp_f']
        feelslike_f = parsed_json['current_observation']['feelslike_f']
        weather = parsed_json['current_observation']['weather']
        wind_mph = parsed_json['current_observation']['wind_mph']
        precip_today_in = parsed_json['current_observation']['precip_today_in']
        today = datetime.date.today()

        print   str(location) + "|" + str(temp_f) + "|" + str(feelslike_f) + "|" + str(weather) + "|" + str(wind_mph) +  
        "|" + str(precip_today_in) + "|" + str(today)

    f.close()
