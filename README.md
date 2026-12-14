# Reading & Parsing JSON Data With Python

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=python-parse-json&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=python-parse-json&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=python-parse-json&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=python-parse-json&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

[<img src="https://img.shields.io/static/v1?label=&message=Json&color=brightgreen" />](https://github.com/topics/json) [<img src="https://img.shields.io/static/v1?label=&message=Python&color=important" />](https://github.com/topics/python)


- [What is JSON?](#what-is-json)
- [Converting JSON string to Python object](#converting-json-string-to-python-object)
- [Converting JSON file to Python object](#converting-json-file-to-python-object)
- [Converting Python object to JSON string](#converting-python-object-to-json-string)
- [Writing Python object to a JSON file](#writing-python-object-to-a-json-file)
- [Converting custom Python objects to JSON objects](#converting-custom-python-objects-to-json-objects)
- [Creating Python class objects from JSON objects](#creating-python-class-objects-from-json-objects)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)


JSON is a common standard used by websites and APIs and even natively supported by modern databases such as PostgreSQL. In this article, we’ll present a tutorial on how to handle JSON data with Python

For a detailed explanation, see our [blog post](https://oxylabs.io/blog/python-parse-json?utm_source=github&utm_medium=referral&utm_content=python-parse-json&groupid=877).

## What is JSON?

JSON, or JavaScript Object Notation, is a format that uses text to store data objects:

```json
{
   "name": "United States",
   "population": 331002651,
   "capital": "Washington D.C.",
   "languages": [
      "English",
      "Spanish"
   ]
}
```

## Converting JSON string to Python object

Let’s start with a simple example:

```python
# JSON string
country = '{"name": "United States", "population": 331002651}'
print(type(country))
```

The output of this snippet will confirm that this is indeed a string:

```python
<class 'str'>
```

We can call the `json.loads()` method and provide this string as a parameter.

```python
import json

country = '{"name": "United States", "population": 331002651}'
country_dict = json.loads(country)

print(type(country))
print(type(country_dict))
```

The output of this snippet will confirm that the JSON data, which was a string, is now a Python dictionary.

```python
<class 'str'>
<class 'dict'>
```

This dictionary can be accessed as usual:

```python
print(country_dict['name'])
# OUTPUT:   United States
```

It is important to note here that the `json.loads()` method will not always return a dictionary. The data type that is returned will depend on the input string. For example, this JSON string will return a list, not a dictionary.

```
countries = '["United States", "Canada"]'
counties_list= json.loads(countries)

print(type(counties_list))
# OUTPUT:  <class 'list'>
```

Similarly, if the JSON string contains `true`, it will be converted to Python equivalent boolean value, which is `True`.

```
import json
 
bool_string = 'true'
bool_type = json.loads(bool_string)
print(bool_type)
# OUTPUT:  True
```

The following table shows JSON objects and the Python data types after conversion. For more details, see [Python docs](https://docs.python.org/3/library/json.html#json-to-py-table).

## Converting JSON file to Python object

Save the following JSON data as a new file and name it `united_states.json`:

```json
{
   "name": "United States",
   "population": 331002651,
   "capital": "Washington D.C.",
   "languages": [
      "English",
      "Spanish"
   ]
}
```

Enter this Python script in a new file:

```python
import json

with open('united_states.json') as f:
  data = json.load(f)

print(type(data))
```

Running this Python file prints the following:

```py'
<class 'dict'>
```

The dictionary keys can be checked as follows:

```py'
print(data.keys())
# OUTPUT:  dict_keys(['name', 'population', 'capital', 'languages'])
```

Using this information, the value of `name` can be printed as follows:

```python
data['name']
# OUTPUT:  United States
```

## Converting Python object to JSON string

Save this code in a new file as a Python script:

```python
import json

languages = ["English","French"]
country = {
    "name": "Canada",
    "population": 37742154,
    "languages": languages,
    "president": None,
}

country_string = json.dumps(country)
print(country_string)
```

When this file is run with Python, the following output is printed:

```python
{"name": "Canada", "population": 37742154, "languages": ["English", "French"],
 "president": null}
```

Lists can be converted to JSON as well. Here is the Python script and its output:

```python
import json

languages = ["English", "French"]

languages_string = json.dumps(languages)
print(languages_string)
# OUTPUT:   ["English", "French"]
```

It’s not just limited to a dictionary and a list. `string`, `int`, `float`, `bool` and even `None` value can be converted to JSON. 

## Writing Python object to a JSON file

The method used to write a JSON file is `dump()`:

```python
import json

# Tuple is encoded to JSON array.
languages = ("English", "French")
# Dictionary is encoded to JSON object.
country = {
    "name": "Canada",
    "population": 37742154,
    "languages": languages,
    "president": None,
}

with open('countries_exported.json', 'w') as f:
    json.dump(country, f)
```

 To make it more readable, we can pass one more parameter to the `dump()` function as follows:

```python
json.dump(country, f, indent=4)
```

This time when you run the code, it will be nicely formatted with indentation of 4 spaces:

```json
{
    "languages": [
        "English", 
        "French"
    ], 
    "president": null, 
    "name": "Canada", 
    "population": 37742154
}
```

## Converting custom Python objects to JSON objects

Save the following code as a Python script and run it:

```python
import json

class Country:
    def __init__(self, name, population, languages):
        self.name = name    
        self.population = population
        self.languages = languages

    
canada = Country("Canada", 37742154, ["English", "French"])

print(json.dumps(canada))
# OUTPUT:   TypeError: Object of type Country is not JSON serializable
```

To convert the objects to JSON, we need to write a new class that extends JSONEncoder:

```python
import json 
 
class CountryEncoder(json.JSONEncoder):
    def default(self, o): 
        if isinstance(o, Country):
           # JSON object would be a dictionary.
						return {
                "name" : o.name,
                "population": o.population,
                "languages": o.languages
            } 
        else:
            # Base class will raise the TypeError.
            return super().default(o)
```

This class can now be supplied to the `json.dump()` as well as `json.dumps()` methods.

```python
print(json.dumps(canada, cls=CountryEncoder))
# OUTPUT:  {“name": "Canada", "population": 37742154, "languages": ["English", "French"]}
```

## Creating Python class objects from JSON objects

Using a custom encoder, we were able to write code like this:

```python
# Create an object of class Country
canada = Country("Canada", 37742154, ["English", "French"])
# Use json.dump() to create a JSON file in writing mode
with open('canada.json','w') as f:
    json.dump(canada,f, cls=CountryEncoder)
```

If we try to parse this JSON file using the `json.load()` method, we will get a dictionary:

```python
with open('canada.json','r') as f:
    country_object = json.load(f)
# OUTPUT:  <type ‘dict'>
```

To get an instance of the `Country` class instead of a dictionary, we need to create a custom decoder:

```python
import json
 
class CountryDecoder(json.JSONDecoder):
    def __init__(self, object_hook=None, *args, **kwargs):
        super().__init__(object_hook=self.object_hook, *args, **kwargs)

    def object_hook(self, o):
        decoded_country =  Country(
            o.get('name'), 
            o.get('population'), 
            o.get('languages'),
        )
        return decoded_country
```

Finally, we can call the `json.load()` method and set the `cls` parameter to `CountryDecoder` class.

```python
with open('canada.json','r') as f:
    country_object = json.load(f, cls=CountryDecoder)

print(type(country_object))
# OUTPUT:  <class ‘Country'>
```


If you wish to find out more about Reading & Parsing JSON Data With Python, see our [blog post](https://oxylabs.io/blog/python-parse-json?utm_source=github&utm_medium=referral&utm_content=python-parse-json&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| String to object | `json.loads` turning a JSON string into Python dicts and lists |
| File to object | `json.load` reading a document straight from a file handle |
| Object to string | `json.dumps`, with indentation and key sorting for readable output |
| Object to file | `json.dump` writing a structure back out to disk |
| Custom types | A class encoded to JSON with a custom encoder rather than by hand |
| JSON to classes | A decoder hook rebuilding class instances from parsed JSON |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=python-parse-json&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What is the difference between `json.load` and `json.loads`?

`json.loads` takes a string, `json.load` takes a file-like object. The same pairing applies to `json.dumps` and `json.dump` in the other direction — the `s` is for string.

### How do I keep the key order when writing JSON?

`json.dumps` preserves insertion order by default, since Python dictionaries are ordered. Pass `sort_keys=True` if you would rather have a stable alphabetical order, which makes diffs between generated files far easier to read.

### Why do I get `TypeError: Object of type X is not JSON serializable`?

Because the encoder only knows the built-in types. Give it a `default` function or subclass `JSONEncoder` to say how your object should be represented — both approaches are shown above.

### How do I parse JSON returned by an API or a scraper?

Exactly as in these examples: take the response body and pass it to `json.loads`. Many Oxylabs [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=python-parse-json&groupid=877) targets return parsed JSON already, so there is no HTML to handle at all — the response is the structured record.

### What should I do with invalid JSON?

Catch `json.JSONDecodeError` and look at its `pos` and `lineno`, which point at the offending character. Trailing commas, single quotes and unescaped newlines are the usual causes — all legal in Python literals and all invalid in JSON.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=python-parse-json&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=python-parse-json&groupid=877)
- [Reading and parsing JSON data with Python](https://oxylabs.io/blog/python-parse-json?utm_source=github&utm_medium=referral&utm_content=python-parse-json&groupid=877) — the full write-up
- [The `json` module](https://docs.python.org/3/library/json.html) — the Python standard library reference
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=python-parse-json&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=python-parse-json&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
