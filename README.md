### EX8 Web Scraping On E-commerce platform using BeautifulSoup
### REG NO: 212225230241
### DATE: 01/12/2026
### AIM: To perform Web Scraping on Amazon using (beautifulsoup) Python.
### Description: 
<div align = "justify">
Web scraping is the process of extracting data from various websites and parsing it. In other words, it’s a technique 
to extract unstructured data and store that data either in a local file or in a database. 
There are many ways to collect data that involve a huge amount of hard work and consume a lot of time. Web scraping can save programmers many hours. Beautiful Soup is a Python web scraping library that allows us to parse and scrape HTML and XML pages. 
One can search, navigate, and modify data using a parser. It’s versatile and saves a lot of time.
<p>The basic steps involved in web scraping are:
<p>1) Loading the document (HTML content)
<p>2) Parsing the document
<p>3) Extraction
<p>4) Transformation

### Procedure:

1) Import necessary libraries (requests, BeautifulSoup, re, matplotlib.pyplot).
2) Define convert_price_to_float(price) Function: to Remove non-numeric characters from a price string and convert it to a float.
3) Define get_amazon_products(search_query) Function: to Scrape Amazon for product information based on the search query.
4) Fetch and parse the HTML content then Extract product names and prices from the search results and Sort product information based on converted prices in ascending order.
5) Return sorted product data as a list of dictionaries.
6) Call get_amazon_products(search_query) to get product data based on the user's search query.
7) Check if products are found; if not, display "No products found."
8) Visualize Product Data using a Bar Chart

### Program:
```PYTHON

import requests
from bs4 import BeautifulSoup
import matplotlib.pyplot as plt
import re

def convert_price_to_float(price_str):
    clean_price = re.sub(r'[^\d.]', '', price_str)
    return float(clean_price) if clean_price else 0.0


def get_amazon_products(search_query):

    base_url = 'https://www.amazon.in'

    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
        'Accept-Language': 'en-IN,en;q=0.9'
    }

    params = {'k': search_query}

    products_data = []

    try:
        response = requests.get(
            base_url + '/s',
            params=params,
            headers=headers,
            timeout=15
        )

        print("\nHTTP Status Code:", response.status_code)
        print("Response URL:", response.url)

        if response.status_code == 200:

            soup = BeautifulSoup(response.content, 'html.parser')

            if soup.find('form', {'action': '/errors/validateCaptcha'}):
                print("Amazon CAPTCHA detected.")
                return products_data

            products = soup.find_all(
                'div',
                {'data-component-type': 's-search-result'}
            )

            print("Products found:", len(products))

            for product in products:

                title = product.find('h2')

                price = product.find(
                    'span',
                    {'class': 'a-price-whole'}
                )

                rating = product.find(
                    'span',
                    {'class': 'a-icon-alt'}
                )

                if title and price:

                    product_name = title.get_text(strip=True)

                    product_price = convert_price_to_float(
                        price.get_text(strip=True)
                    )

                    product_rating = (
                        rating.get_text(strip=True)
                        if rating else "No rating"
                    )

                    products_data.append({
                        'Product': product_name,
                        'Price': product_price,
                        'Rating': product_rating
                    })

                    print("\nProduct:", product_name)
                    print("Price: ₹", product_price)
                    print("Rating:", product_rating)
                    print("-----------------------------")

        else:
            print("Failed to retrieve Amazon content.")
            print("Status Code:", response.status_code)

    except requests.exceptions.Timeout:
        print("Request timed out.")

    except requests.exceptions.RequestException as e:
        print("Connection Error:", e)

    return sorted(
        products_data,
        key=lambda x: x['Price']
    )


def visualize_product_data(products):

    if products:

        product_names = [
            product['Product'][:40]
            for product in products
        ]

        product_prices = [
            product['Price']
            for product in products
        ]

        plt.figure(figsize=(12, 8))

        plt.barh(
            product_names,
            product_prices,
            color='skyblue'
        )

        plt.xlabel('Price in INR')
        plt.ylabel('Product')

        plt.title('Amazon Product Price Comparison')

        plt.tight_layout()
        plt.show()

    else:
        print("\nNo products to display.")


# Main execution block

if __name__ == "__main__":

    search_query = input(
        'Enter product to search on Amazon: '
    )

    products = get_amazon_products(search_query)

    visualize_product_data(products)

```

### Output:
<img width="952" height="540" alt="image" src="https://github.com/user-attachments/assets/c58a7d41-1eac-44a9-bb73-0e8d22f84a7a" />

<img width="952" height="530" alt="image" src="https://github.com/user-attachments/assets/d86924a1-958e-4c55-8b59-a951838f1316" />

<img width="950" height="507" alt="image" src="https://github.com/user-attachments/assets/32bb151e-df15-4e5c-b572-b8fc0337cfb0" />

<img width="856" height="568" alt="image" src="https://github.com/user-attachments/assets/75f38fcd-b281-4c60-8634-9641f0141e87" />

### Result:
Thus, To perform Web Scraping on Amazon using (beautifulsoup) Python has been executed successfully.
