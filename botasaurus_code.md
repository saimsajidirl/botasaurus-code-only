# Botasaurus Code Reference

## Install

```bash
python -m pip install --upgrade botasaurus
```

```bash
python -m pip install capsolver_extension_python
```

```bash
python -m pip install selenium_wire
```

```bash
python -m pip install --upgrade bota botasaurus botasaurus-api botasaurus-requests botasaurus-driver botasaurus-proxy-authentication botasaurus-server botasaurus-humancursor
```

## Project Setup

```bash
mkdir my-botasaurus-project
cd my-botasaurus-project
code .
```

```bash
python main.py
```

## Browser Scraper — Basic

```python
from botasaurus.browser import browser, Driver

@browser
def scrape_heading_task(driver: Driver, data):
    driver.get("https://www.omkar.cloud/")
    heading = driver.get_text("h1")
    return {
        "heading": heading
    }

scrape_heading_task()
```

## Request Scraper — Basic

```python
from botasaurus.request import request, Request
from botasaurus.soupify import soupify

@request
def scrape_heading_task(request: Request, data):
    response = request.get("https://www.omkar.cloud/")
    soup = soupify(response)
    heading = soup.find('h1').get_text()
    return {
        "heading": heading
    }

scrape_heading_task()
```

## Cloudflare — Connection Challenge (Browser)

```python
from botasaurus.browser import browser, Driver

@browser
def scrape_heading_task(driver: Driver, data):
    driver.google_get("https://www.cloudflare.com/en-in/")
    driver.prompt()
    heading = driver.get_text('h1')
    return heading

scrape_heading_task()
```

## Cloudflare — Connection Challenge (Request)

```python
from botasaurus.request import request, Request

@request(max_retry=10)
def scrape_heading_task(request: Request, data):
    response = request.get("https://www.cloudflare.com/en-in/")
    print(response.status_code)
    response.raise_for_status()
    return response.text

scrape_heading_task()
```

## Cloudflare — JS + Captcha Challenge

```python
from botasaurus.browser import browser, Driver

@browser
def scrape_heading_task(driver: Driver, data):
    driver.google_get("https://nopecha.com/demo/cloudflare", bypass_cloudflare=True)
    driver.prompt()

scrape_heading_task()
```

## UI Scraper — Starter Template

```bash
git clone https://github.com/omkarcloud/botasaurus-starter my-botasaurus-project
cd my-botasaurus-project
```

```bash
python -m pip install -r requirements.txt
python run.py install
```

```bash
python run.py
```

## UI Scraper — Scraper Function

```python
from botasaurus.request import request, Request
from botasaurus.soupify import soupify

@request
def scrape_heading_task(request: Request, data):
    response = request.get(data["link"])
    soup = soupify(response)
    heading = soup.find('h1').get_text()
    return {
        "heading": heading
    }
```

## UI Scraper — Register Scraper

```python
from botasaurus_server.server import Server
from src.scrape_heading_task import scrape_heading_task

Server.add_scraper(scrape_heading_task)
```

## UI Scraper — Input Controls (Simple)

```javascript
/**
 * @typedef {import('../../frontend/node_modules/botasaurus-controls/dist/index').Controls} Controls
 */

/**
 * @param {Controls} controls
 */
function getInput(controls) {
    controls
        .link('link', { isRequired: true, defaultValue: "https://stackoverflow.blog/open-source" })
}
```

## UI Scraper — Input Controls (Complex)

```javascript
/**
 * @typedef {import('../../frontend/node_modules/botasaurus-controls/dist/index').Controls} Controls
 */

/**
 * @param {Controls} controls
 */
function getInput(controls) {
    controls
        .listOfTexts('queries', {
            defaultValue: ["Web Developers in Bangalore"],
            placeholder: "Web Developers in Bangalore",
            label: 'Search Queries',
            isRequired: true
        })
        .section("Email and Social Links Extraction", (section) => {
            section.text('api_key', {
                placeholder: "2e5d346ap4db8mce4fj7fc112s9h26s61e1192b6a526af51n9",
                label: 'Email and Social Links Extraction API Key',
                helpText: 'Enter your API key to extract email addresses and social media links.',
            })
        })
        .section("Reviews Extraction", (section) => {
            section
                .switch('enable_reviews_extraction', {
                    label: "Enable Reviews Extraction"
                })
                .numberGreaterThanOrEqualToZero('max_reviews', {
                    label: 'Max Reviews per Place (Leave empty to extract all reviews)',
                    placeholder: 20,
                    isShown: (data) => data['enable_reviews_extraction'], defaultValue: 20,
                })
                .choose('reviews_sort', {
                    label: "Sort Reviews By",
                    isRequired: true, isShown: (data) => data['enable_reviews_extraction'], defaultValue: 'newest', options: [{ value: 'newest', label: 'Newest' }, { value: 'most_relevant', label: 'Most Relevant' }, { value: 'highest_rating', label: 'Highest Rating' }, { value: 'lowest_rating', label: 'Lowest Rating' }]
                })
        })
        .section("Language and Max Results", (section) => {
            section
                .addLangSelect()
                .numberGreaterThanOrEqualToOne('max_results', {
                    placeholder: 100,
                    label: 'Max Results per Search Query (Leave empty to extract all places)'
                })
        })
        .section("Geo Location", (section) => {
            section
                .text('coordinates', {
                    placeholder: '12.900490, 77.571466'
                })
                .numberGreaterThanOrEqualToOne('zoom_level', {
                    label: 'Zoom Level (1-21)',
                    defaultValue: 14,
                    placeholder: 14
                })
        })
}
```

## UI Scraper — Input Controls Template

```javascript
/**
 * @typedef {import('../../frontend/node_modules/botasaurus-controls/dist/index').Controls} Controls
 */

/**
 * @param {Controls} controls
 */
function getInput(controls) {
    // Define your controls here.
}
```

## Decorators — List of Items

```python
from botasaurus.browser import browser, Driver

@browser
def scrape_heading_task(driver: Driver, link):
    driver.get(link)
    heading = driver.get_text("h1")
    return heading

scrape_heading_task(["https://www.omkar.cloud/", "https://www.omkar.cloud/blog/", "https://stackoverflow.com/"])
```

## Browser Decorator — Block Images

```python
@browser(
    block_images=True,
)
```

## Browser Decorator — Block Images and CSS

```python
@browser(
    block_images_and_css=True,
)
```

## Browser Decorator — Proxy

```python
@browser(
    proxy="http://username:password@proxy-provider-domain:port"
)
def visit_what_is_my_ip(driver: Driver, data):
    driver.get("https://whatismyipaddress.com/")
    driver.prompt()

visit_what_is_my_ip()
```

## Browser Decorator — Proxy Rotation

```python
@browser(
    proxy=[
        "http://username:password@proxy-provider-domain:port",
        "http://username2:password2@proxy-provider-domain:port"
    ]
)
def visit_what_is_my_ip(driver: Driver, data):
    driver.get("https://whatismyipaddress.com/")
    driver.prompt()

visit_what_is_my_ip()
```

## Browser Decorator — Profile

```python
@browser(
    profile="pikachu"
)
```

## Browser Decorator — Tiny Profile

```python
@browser(
    tiny_profile=True,
    profile="pikachu",
)
```

## Browser Decorator — Headless

```python
@browser(
    headless=True
)
```

## Browser Decorator — Chrome Extensions

```python
from botasaurus.browser import browser, Driver
from chrome_extension_python import Extension

@browser(
    extensions=[
        Extension(
            "https://chromewebstore.google.com/detail/mouse-coordinates/mfohnjojhopfcahiddmeljeholnciakl"
        )
    ],
)
def scrape_while_blocking_ads(driver: Driver, data):
    driver.get("https://example.com/")
    driver.prompt()

scrape_while_blocking_ads()
```

## Browser Decorator — Captcha Solving

```python
from botasaurus.browser import browser, Driver
from capsolver_extension_python import Capsolver

@browser(extensions=[Capsolver(api_key="CAP-MY_KEY")])
def solve_captcha(driver: Driver, data):
    driver.get("https://recaptcha-demo.appspot.com/recaptcha-v2-checkbox.php")
    driver.prompt()

solve_captcha()
```

## Browser Decorator — Language

```python
from botasaurus.lang import Lang

@browser(
    lang=Lang.Hindi,
)
```

## Browser Decorator — User Agent and Window Size

```python
from botasaurus.browser import browser, Driver
from botasaurus.user_agent import UserAgent
from botasaurus.window_size import WindowSize

@browser(
    user_agent=UserAgent.RANDOM,
    window_size=WindowSize.RANDOM,
)
def visit_whatsmyua(driver: Driver, data):
    driver.get("https://www.whatsmyua.info/")
    driver.prompt()

visit_whatsmyua()
```

## Browser Decorator — Hashed User Agent and Window Size (Profiles)

```python
from botasaurus.browser import browser, Driver
from botasaurus.user_agent import UserAgent
from botasaurus.window_size import WindowSize

@browser(
    profile="pikachu",
    user_agent=UserAgent.HASHED,
    window_size=WindowSize.HASHED,
)
def visit_whatsmyua(driver: Driver, data):
    driver.get("https://www.whatsmyua.info/")
    driver.prompt()

visit_whatsmyua()
visit_whatsmyua()
```

## Browser Decorator — Chrome Arguments

```python
@browser(
    add_arguments=['--headless=new'],
)
```

## Browser Decorator — Dynamic Chrome Arguments

```python
def get_arguments(data):
    return ['--headless=new']

@browser(
    add_arguments=get_arguments,
)
```

## Browser Decorator — Wait for Complete Page Load

```python
@browser(
    wait_for_complete_page_load=False,
)
```

## Browser Decorator — Reuse Driver

```python
from botasaurus.browser import browser, Driver

@browser
def scrape_data(driver: Driver, link):
    driver.get(link)

scrape_data(["https://www.omkar.cloud/", "https://www.omkar.cloud/blog/", "https://stackoverflow.com/"])
```

```python
from botasaurus.browser import browser, Driver

@browser(
    reuse_driver=True
)
def scrape_data(driver: Driver, link):
    driver.get(link)

scrape_data(["https://www.omkar.cloud/", "https://www.omkar.cloud/blog/", "https://stackoverflow.com/"])
```

## Browser Decorator — Close Driver

```python
scrape_data.close()
```

## Browser Fetch API — Reduce Proxy Costs

```python
from botasaurus.browser import browser, Driver
from botasaurus.soupify import soupify

@browser(
    reuse_driver=True,
    max_retry=5,
)
def scrape_data(driver: Driver, link):
    if driver.config.is_new:
        driver.google_get(link)

    response = driver.requests.get(link)
    response.raise_for_status()
    html = response.text

    soup = soupify(html)
    stock_name = soup.select_one('[data-testid="quote-hdr"] h1').get_text()
    stock_price = soup.select_one('[data-testid="qsp-price"]').get_text()

    return {
        "stock_name": stock_name,
        "stock_price": stock_price,
    }

links = [
    "https://finance.yahoo.com/quote/AAPL/",
    "https://finance.yahoo.com/quote/GOOG/",
    "https://finance.yahoo.com/quote/MSFT/",
]

scrape_data(links)
```

## Browser Fetch API — Rate Limit Delay

```python
driver.sleep(1.13)
response = driver.requests.get(link)
```

## Browser Fetch API — Cookie Too Large

```python
response = driver.requests.get(link)

if response.status_code == 400:
    driver.delete_cookies()
    driver.short_random_sleep()
    response = driver.requests.get(link)
```

## Browser Fetch API — Parallel Requests

```python
driver.requests.get_mank(links)
```

## Browser Decorator — Dynamic Profile and Proxy (Functions)

```python
from botasaurus.browser import browser, Driver

def get_profile(data):
    return data["profile"]

def get_proxy(data):
    return data["proxy"]

@browser(profile=get_profile, proxy=get_proxy)
def scrape_heading_task(driver: Driver, data):
    profile, proxy = driver.config.profile, driver.config.proxy
    print(profile, proxy)
    return profile, proxy

data = [
    {"profile": "pikachu", "proxy": "http://142.250.77.228:8000"},
    {"profile": "greyninja", "proxy": "http://142.250.77.229:8000"},
]

scrape_heading_task(data)
```

## Browser Decorator — Dynamic Profile and Proxy (Direct)

```python
from botasaurus.browser import browser, Driver

@browser
def scrape_heading_task(driver: Driver, data):
    profile, proxy = driver.config.profile, driver.config.proxy
    print(profile, proxy)
    return profile, proxy

scrape_heading_task(
    profile='pikachu',
    proxy="http://142.250.77.228:8000",
)
```

## Profile Data — driver.profile

```python
from botasaurus.browser import browser, Driver

def get_profile(data):
    return data["profile"]

@browser(profile=get_profile)
def run_profile_task(driver: Driver, data):
    driver.profile = {
        'name': 'Amit Sharma',
        'age': 30
    }

    driver.profile['name'] = 'Amit Verma'
    del driver.profile['age']
    print(driver.profile)
    driver.profile = None

run_profile_task([{"profile": "amit"}])
```

## Profile Data — Profiles Utility

```python
from botasaurus.profiles import Profiles

Profiles.set_profile('amit', {'name': 'Amit Sharma', 'age': 30})
Profiles.set_profile('rahul', {'name': 'Rahul Verma', 'age': 30})

profile = Profiles.get_profile('amit')
print(profile)

all_profiles = Profiles.get_profiles()
print(all_profiles)

random_profiles = Profiles.get_profiles(random=True)
print(random_profiles)

Profiles.delete_profile('amit')
```

## Driver — Visiting URLs

```python
driver.get("https://www.example.com")
driver.google_get("https://www.example.com")
driver.get_via("https://www.example.com", referer="https://duckduckgo.com/")
driver.get_via_this_page("https://www.example.com")
```

## Driver — Finding Elements

```python
from botasaurus.browser import Wait

search_results = driver.select(".search-results", wait=Wait.SHORT)
all_links = driver.select_all("a")
search_results = driver.wait_for_element(".search-results", wait=Wait.LONG)
hello_mom = driver.get_element_with_exact_text("Hello Mom", wait=Wait.VERY_LONG)
```

## Driver — Interacting with Elements

```python
driver.type("input[name='username']", "john_doe")
driver.click("button.submit")
element = driver.select("button.submit")
element.click()
element.select_option("select#fruits", index=2)
```

## Driver — Retrieving Element Properties

```python
header_text = driver.get_text("h1")
error_message = driver.get_element_containing_text("Error: Invalid input")
image_url = driver.select("img.logo").get_attribute("src")
```

## Driver — Parent-Child Elements

```python
parent_element = driver.select(".parent")
child_element = parent_element.select(".child")
child_element.click()
```

## Driver — Executing JavaScript

```python
result = driver.run_js("script.js")
result = driver.run_js("return document.title")
pikachu = driver.run_js("return args.pokemon", {"pokemon": 'pikachu'})
text_content = driver.select("body").run_js("(el) => el.textContent")
```

## Driver — Human Mode

```python
driver.get(
  "https://nopecha.com/demo/cloudflare",
)

driver.long_random_sleep()

iframe = driver.get_element_at_point(160, 290)
checkbox = iframe.get_element_at_point(30, 30)

driver.enable_human_mode()
checkbox.click()
driver.disable_human_mode()

driver.prompt()
```

## Driver — Drag and Drop

```python
driver.get("https://react-dnd.github.io/react-dnd/examples/tutorial")

draggable = driver.select('[draggable="true"]')
droppable = driver.select('[data-testid="(3,6)"]')

draggable.drag_and_drop_to(droppable)

driver.prompt()
```

## Driver — Shadow Root Elements

```python
driver.get("https://nopecha.com/demo/cloudflare")

driver.long_random_sleep()

shadow_root_element = driver.select('[name="cf-turnstile-response"]').parent
iframe = shadow_root_element.get_shadow_root()
content = iframe.get_shadow_root()

print(content.select("label", wait = 8).text)

driver.prompt()
```

## Driver — Monitoring Requests

```python
from botasaurus.browser import browser, Driver, cdp

@browser()
def scrape_responses_task(driver: Driver, data):
    def after_response_handler(
        request_id: str,
        response: cdp.network.Response,
        event: cdp.network.ResponseReceived,
    ):
        url = response.url
        status = response.status
        headers = response.headers

        print(
            "after_response_handler",
            {
                "request_id": request_id,
                "url": url,
                "status": status,
                "headers": headers,
            },
        )

        driver.responses.append(request_id)

    driver.after_response_received(after_response_handler)
    driver.get("https://example.com/")
    collected_responses = driver.responses.collect()

    return collected_responses

scrape_responses_task()
```

## Driver — Iframes

```python
driver.get("https://www.freecodecamp.org/news/using-entity-framework-core-with-mongodb/")
iframe = driver.get_iframe_by_link("www.youtube.com/embed")
# OR
# iframe = driver.select_iframe(".embed-wrapper iframe")
freecodecamp_youtube_subscribers_count = iframe.select(".ytp-title-expanded-subtitle").text
print(freecodecamp_youtube_subscribers_count)
```

## Driver — CDP Command

```python
from botasaurus.browser import browser, Driver, cdp
driver.run_cdp_command(cdp.page.navigate(url='https://stackoverflow.blog/open-source'))
```

## Driver — Miscellaneous

```python
form.type("input[name='password']", "secret_password")
container.is_element_present(".button")
page_html = driver.page_html
driver.select(".footer").scroll_into_view()
driver.close()
```

## Driver — Prompt (Pause for Inspection)

```python
driver.prompt()
```

## Authenticated Proxy — Selenium Wire (Detected)

```python
from seleniumwire import webdriver

proxy_options = {
    'proxy': {
        'http': 'http://username:password@proxy-provider-domain:port',
        'https': 'http://username:password@proxy-provider-domain:port',
    }
}

driver = webdriver.Chrome(seleniumwire_options=proxy_options)

link = 'https://fingerprint.com/products/bot-detection/'
driver.get("https://www.google.com/")
driver.execute_script(f'window.location.href = "{link}"')

input("Press Enter to exit...")
driver.quit()
```

## Authenticated Proxy — Botasaurus (Not Detected)

```python
from botasaurus.browser import browser, Driver

@browser(proxy="http://username:password@proxy-provider-domain:port")
def scrape_heading_task(driver: Driver, data):
    driver.google_get("https://fingerprint.com/products/bot-detection/")
    driver.prompt()

scrape_heading_task()
```

## Proxy — Test Connection

```python
from botasaurus.browser import browser, Driver

@browser(proxy="http://username:password@proxy-provider-domain:port")
def visit_what_is_my_ip(driver: Driver, data):
    driver.get("https://whatismyipaddress.com/")
    driver.prompt()

visit_what_is_my_ip()
```

## Request Decorator — Proxy

```python
@request(
    proxy="http://username:password@proxy-provider-domain:port"
)
```

## All Decorators — Parallel

```python
from botasaurus.browser import browser, Driver

@browser(parallel=3, data=["https://stackoverflow.blog/open-source", "https://stackoverflow.blog/ai", "https://stackoverflow.blog/productivity",])
def scrape_heading_task(driver: Driver, link):
    driver.get(link)
    heading = driver.get_text('h1')
    return heading

scrape_heading_task()
```

## All Decorators — Cache

```python
from botasaurus.browser import browser, Driver

@browser(cache=True, data=["https://stackoverflow.blog/open-source", "https://stackoverflow.blog/ai", "https://stackoverflow.blog/productivity",])
def scrape_heading_task(driver: Driver, link):
    driver.get(link)
    heading = driver.get_text('h1')
    return heading

print(scrape_heading_task())
print(scrape_heading_task())
```

## All Decorators — Metadata

```python
from botasaurus.task import task

@task()
def scrape_heading_task(data, metadata):
    print("metadata:", metadata)
    print("data:", data)

data = [
    {"profile": "pikachu", "proxy": "http://142.250.77.228:8000"},
    {"profile": "greyninja", "proxy": "http://142.250.77.229:8000"},
]
scrape_heading_task(
  data,
  metadata={"api_key": "BDEC26..."}
)
```

## All Decorators — Async Queue (Google Maps)

```python
from botasaurus.browser import browser, Driver, AsyncQueueResult
from botasaurus.request import request, Request
import json

def extract_title(html):
    return json.loads(
        html.split(";window.APP_INITIALIZATION_STATE=")[1].split(";window.APP_FLAGS")[0]
    )[5][3][2][1]

@request(
    parallel=5,
    async_queue=True,
    max_retry=5,
)
def scrape_place_title(request: Request, link, metadata):
    cookies = metadata["cookies"]
    html = request.get(link, cookies=cookies, timeout=12).text
    title = extract_title(html)
    print("Title:", title)
    return title

def has_reached_end(driver):
    return driver.select('p.fontBodyMedium > span > span') is not None

def extract_links(driver):
    return driver.get_all_links('[role="feed"] > div > div > a')

@browser()
def scrape_google_maps(driver: Driver, link):
    driver.google_get(link, accept_google_cookies=True)

    scrape_place_obj: AsyncQueueResult = scrape_place_title()
    cookies = driver.get_cookies_dict()

    while True:
        links = extract_links(driver)
        scrape_place_obj.put(links, metadata={"cookies": cookies})

        print("scrolling")
        driver.scroll_to_bottom('[role="feed"]')

        if has_reached_end(driver):
            break

    results = scrape_place_obj.get()
    return results

scrape_google_maps("https://www.google.com/maps/search/web+developers+in+bangalore")
```

## All Decorators — Run Async

```python
from botasaurus.browser import browser, Driver
from time import sleep

@browser(run_async=True)
def scrape_heading(driver: Driver, data):
    sleep(5)
    return {}

if __name__ == "__main__":
    result1 = scrape_heading()
    result2 = scrape_heading()

    result1.get()
    result2.get()
```

## All Decorators — Close on Crash

```python
from botasaurus.browser import browser, Driver

@browser(
    close_on_crash=False
)
def scrape_heading_task(driver: Driver, data):
    raise Exception("An error occurred during scraping.")

scrape_heading_task()
```

## All Decorators — Output Filename

```python
from botasaurus.task import task

@task(output="my-output")
def scrape_heading_task(data):
    return {"heading": "Hello, Mom!"}

scrape_heading_task()
```

## All Decorators — Disable Output

```python
from botasaurus.task import task

@task(output=None)
def scrape_heading_task(data):
    return {"heading": "Hello, Mom!"}

scrape_heading_task()
```

## All Decorators — Dynamic Output

```python
from botasaurus.task import task
from botasaurus import bt

def write_output(data, result):
    json_filename = bt.write_json(result, 'data')
    excel_filename = bt.write_excel(result, 'data')
    bt.zip_files([json_filename, excel_filename])

@task(output=write_output)
def scrape_heading_task(data):
    return {"heading": "Hello, Mom!"}

scrape_heading_task()
```

## All Decorators — Upload to S3

```python
from botasaurus.task import task
from botasaurus import bt

def write_output(data, result):
    json_filename = bt.write_json(result, 'data')
    bt.upload_to_s3(json_filename, 'my-magical-bucket', "AWS_ACCESS_KEY", "AWS_SECRET_KEY")

@task(output=write_output)
def scrape_heading_task(data):
    return {"heading": "Hello, Mom!"}

scrape_heading_task()
```

## All Decorators — Multiple Output Formats

```python
from botasaurus.task import task
from botasaurus import bt

@task(output_formats=[bt.Formats.JSON, bt.Formats.EXCEL])
def scrape_heading_task(data):
    return {"heading": "Hello, Mom!"}

scrape_heading_task()
```

## All Decorators — Exception Handling

```python
@browser(
    raise_exception=True,
    max_retry=5,
    retry_wait=10,
    must_raise_exceptions=[CustomException],
    create_error_logs=False
)
def scrape_heading_task(driver: Driver, data):
  # ...
```

## bt Utility — JSON

```python
from botasaurus import bt

data = {"name": "pikachu", "power": 101}
bt.write_json(data, "output")
loaded_data = bt.read_json("output")
```

## bt Utility — Excel

```python
from botasaurus import bt

data = {"name": "pikachu", "power": 101}
bt.write_excel(data, "output")
loaded_data = bt.read_excel("output")
```

## bt Utility — CSV

```python
from botasaurus import bt

data = {"name": "pikachu", "power": 101}
bt.write_csv(data, "output")
loaded_data = bt.read_csv("output")
```

## bt Utility — HTML

```python
from botasaurus import bt

html_content = "<html><body><h1>Hello, Mom!</h1></body></html>"
bt.write_html(html_content, "output")
```

## bt Utility — Temp Files

```python
from botasaurus import bt

data = {"name": "pikachu", "power": 101}
bt.write_temp_json(data)
bt.write_temp_csv(data)
bt.write_temp_html("<html><body><h1>Hello, Mom!</h1></body></html>")
```

## bt Utility — Data Cleaning

```python
text = "The price is $19.99 and the website is https://www.example.com"
numbers = bt.extract_numbers(text)
links = bt.extract_links(text)
```

## Local Storage

```python
from botasaurus.local_storage import LocalStorage

LocalStorage.set_item("credits_used", 100)
print(LocalStorage.get_item("credits_used", 0))
```

## soupify

```python
from botasaurus.soupify import soupify
from botasaurus.request import request, Request
from botasaurus.browser import browser, Driver

@request
def get_heading_from_request(req: Request, data):
   response = req.get("https://www.example.com")
   soup = soupify(response)
   heading = soup.find("h1").text
   print(f"Page Heading: {heading}")

@browser
def get_heading_from_driver(driver: Driver, data):
   driver.get("https://www.example.com")

   page_soup = soupify(driver)
   page_heading = page_soup.find("h1").text
   print(f"Heading from Driver's Soup: {page_heading}")

   body_soup = soupify(driver.select("body"))
   body_heading = body_soup.find("h1").text
   print(f"Heading from Element's Soup: {body_heading}")

get_heading_from_request()
get_heading_from_driver()
```

## IP Utils

```python
from botasaurus.ip_utils import IPUtils

current_ip = IPUtils.get_ip()
print(current_ip)

ip_info = IPUtils.get_ip_info()
print(ip_info)
```

## Cache — Basic Usage

```python
from botasaurus.task import task
from botasaurus.cache import Cache

@task
def scrape_data(data):
    return {"processed": data}

input_data = {"key": "value"}

Cache.put('scrape_data', input_data, scrape_data(input_data))

if Cache.has('scrape_data', input_data):
    cached_data = Cache.get('scrape_data', input_data)
    print(f"Cached data: {cached_data}")

Cache.remove('scrape_data', input_data)
Cache.clear('scrape_data')
```

## Cache — Count Cached Items

```python
from botasaurus.cache import Cache

Cache.print_cached_items_count('scraping_function')
```

## Cache — Filter Cached/Uncached Items

```python
from botasaurus.cache import Cache

all_items = ['1', '2', '3', '4', '5']

cached_items = Cache.filter_items_in_cache('scraping_function', all_items)
print(cached_items)

uncached_items = Cache.filter_items_not_in_cache('scraping_function', all_items)
print(uncached_items)
```

## Cache — Delete Specific Items

```python
from botasaurus.cache import Cache

all_items = ['1', '2', '3', '4', '5']
deleted_count = Cache.delete_items('scraping_function', all_items)
print(f"Deleted {deleted_count} items from the cache.")
```

## Cache — Delete Items by Filter

```python
def should_delete_item(item, result):
    if 'Honeypot Item' in result:
        return True
    return False

all_items = ['1', '2', '3', '4', '5']
Cache.delete_items_by_filter('scraping_function', should_delete_item, all_items)
```

## Cache — Delete Items by Filter (Test First)

```python
from botasaurus import bt
from botasaurus.cache import Cache

def should_delete_item(item, result):
    if 'Honeypot Item' in result:
        return True
    return False

test_items = ['1', '2']
scraping_function_name = 'scraping_function'
Cache.delete_items_by_filter(scraping_function_name, test_items, should_delete_item)

for item in test_items:
    if Cache.has(scraping_function_name, item):
        bt.prompt(f"Item {item} was not deleted. Please review the logic of the should_delete_item function.")
```

## Sitemap — G2 Products

```python
from botasaurus import bt
from botasaurus.sitemap import Sitemap, Filters, Extractors

links = (
    Sitemap("https://www.g2.com/sitemaps/sitemap_index.xml.gz")
    .filter(Filters.first_segment_equals("products"))
    .extract(Extractors.extract_link_upto_second_segment())
    .write_links('g2-products')
)
```

## Sitemap — Moral Stories

```python
from botasaurus import bt
from botasaurus.sitemap import Sitemap, Filters

links = (
    Sitemap("https://moralstories26.com/")
    .filter(
        Filters.has_exactly_1_segment(),
        Filters.first_segment_not_equals(
            ["about", "privacy-policy", "akbar-birbal", "animal", "education", "fables", "facts", "family", "famous-personalities", "folktales", "friendship", "funny", "heartbreaking", "inspirational", "life", "love", "management", "motivational", "mythology", "nature", "quotes", "spiritual", "uncategorized", "zen"]
        ),
    )
    .write_links('moral-stories')
)
```

## Sitemap — List Sitemaps

```python
from botasaurus import bt
from botasaurus.sitemap import Sitemap

sitemaps = Sitemap("https://www.omkar.cloud/").write_sitemaps('omkar-sitemaps')
```

## Sitemap — Refresh Cache

```python
from botasaurus import bt
from botasaurus.sitemap import Sitemap, Filters, Extractors
from botasaurus.cache import Cache

links = (
    Sitemap("https://moralstories26.com/", cache=Cache.REFRESH)
    .write_links('moral-stories')
)
```

## Links — Filter

```python
from botasaurus.links import Links, Filters, Extractors

links = [
    "https://finance.yahoo.com/topic/stock-market-news/",
    "https://finance.yahoo.com/topic/morning-brief/",
    "https://finance.yahoo.com/quote/AAPL/",
    "https://finance.yahoo.com/quote/GOOG/"
]

filtered_links = (
    Links(links)
    .filter(Filters.first_segment_equals("quote"))
    .extract(Extractors.extract_link_upto_second_segment())
    .write('stocks')
)
```

## Caching — Anti-Pattern

```python
from botasaurus.request import request, Request
from botasaurus.soupify import soupify

@request
def scrape_data(request: Request, data):
    response = request.get(data)
    soup = soupify(response)
    heading = soup.find('h1').get_text()
    return {"heading": heading}

data_items = [
    "https://stackoverflow.blog/open-source",
    "https://stackoverflow.blog/ai",
    "https://stackoverflow.blog/productivity",
]

scrape_data(data_items)
```

## Caching — Recommended Pattern

```python
from bs4 import BeautifulSoup
from botasaurus.task import task
from botasaurus.request import request, Request
from botasaurus.soupify import soupify

@request(cache=True)
def scrape_html(request: Request, link):
    html = request.get(link).text
    return html

def extract_data(soup: BeautifulSoup):
    heading = soup.find("h1").get_text()
    return {"heading": heading}

@task(cache=True)
def scrape_data(link):
    html = scrape_html(link)
    return extract_data(soupify(html))

data_items = [
    "https://stackoverflow.blog/open-source",
    "https://stackoverflow.blog/ai",
    "https://stackoverflow.blog/productivity",
]

scrape_data(data_items)
```

## Caching — Test extract_data

```python
from bs4 import BeautifulSoup
from botasaurus import bt

def extract_data(soup: BeautifulSoup):
    heading = soup.find('h1').get_text()
    return {"heading": heading}

if __name__ == '__main__':
    bt.write_temp_json(scrape_data("https://stackoverflow.blog/open-source", cache=False))
```

## Production — Request Module Template

```python
from bs4 import BeautifulSoup
from botasaurus.task import task
from botasaurus.request import request, Request, NotFoundException
from botasaurus.soupify import soupify

@request(
    # proxy='http://username:password@datacenter-proxy-domain:proxy-port',
    cache=True,
    max_retry=20,
    output=None,
    close_on_crash=True,
    raise_exception=True,
    create_error_logs=False,
)
def scrape_html(request: Request, link):
    response = request.get(link)
    if response.status_code == 404:
        raise NotFoundException(link)
    response.raise_for_status()
    return response.text

def extract_data(soup: BeautifulSoup):
    heading = soup.find("h1").get_text()
    return {"heading": heading}

@task(
    cache=True,
    close_on_crash=True,
    create_error_logs=False,
    parallel=40,
)
def scrape_data(link):
    html = scrape_html(link)
    return extract_data(soupify(html))

data_items = [
    "https://stackoverflow.blog/open-source",
    "https://stackoverflow.blog/ai",
    "https://stackoverflow.blog/productivity",
]

scrape_data(data_items)
```

## Production — Browser Module Template

```python
from bs4 import BeautifulSoup
from botasaurus.task import task
from botasaurus.browser import browser, Driver, NotFoundException
from botasaurus.soupify import soupify

@browser(
    # proxy='http://username:password@datacenter-proxy-domain:proxy-port',
    # block_images_and_css=True,
    # wait_for_complete_page_load=False,
    cache=True,
    max_retry=5,
    reuse_driver=True,
    output=None,
    close_on_crash=True,
    raise_exception=True,
    create_error_logs=False,
)
def scrape_html(driver: Driver, link):
    if driver.config.is_new:
        driver.google_get(
            link,
            bypass_cloudflare=True,
        )
    response = driver.requests.get(link)

    if response.status_code == 404:
        raise NotFoundException(link)
    response.raise_for_status()

    html = response.text
    return html

def extract_data(soup: BeautifulSoup):
    stock_name = soup.select_one('[data-testid="quote-hdr"] h1').get_text()
    stock_price = soup.select_one('[data-testid="qsp-price"]').get_text()

    return {
        "stock_name": stock_name,
        "stock_price": stock_price,
    }

@task(
    cache=True,
    close_on_crash=True,
    create_error_logs=False,
)
def scrape_data(link):
    html = scrape_html(link)
    return extract_data(soupify(html))

data_items = [
    "https://finance.yahoo.com/quote/AAPL/",
    "https://finance.yahoo.com/quote/GOOG/",
    "https://finance.yahoo.com/quote/MSFT/",
]

scrape_data(data_items)
```

## Anti-Detection — Human Mode

```python
driver.enable_human_mode()
```

## Anti-Detection — Random Delays

```python
driver.short_random_sleep()
driver.long_random_sleep()
```

## Anti-Detection — Remove Default Browser Check

```python
@browser(remove_default_browser_check_argument=True)
```

## Close Chrome Instances

```bash
python -m close_chrome
```

## Docker

```bash
git clone https://github.com/omkarcloud/botasaurus-starter my-botasaurus-project
cd my-botasaurus-project
docker-compose build
docker-compose up
```

## Gitpod

```bash
python run.py
```

## VM — Install Bota

```bash
curl -sL https://raw.githubusercontent.com/omkarcloud/botasaurus/master/vm-scripts/install-bota.sh | bash
```

## VM — Install Data Scraper

```bash
python3 -m bota install-scraper --repo-url https://github.com/omkarcloud/botasaurus-starter
```

## VM — Headful Browser in VM

```python
@browser(enable_xvfb_virtual_display=True)
```

## VM — Scraper Retries

```bash
python3 -m bota install-scraper --repo-url <your-repo> --max-retry=5
```

```bash
python3 -m bota install-scraper --repo-url <your-repo> --max-retry=unlimited
```

## VM — Check Logs

```bash
journalctl -u botasaurus-starter.service -b
```

## VM — Upload to S3

```python
from botasaurus import bt
bt.upload_to_s3('data.json', 'my-bucket', "AWS_ACCESS_KEY", "AWS_SECRET_KEY")
```

## VM — Restart

```bash
shutdown -r now
```

## VM — UI Scraper Setup

```bash
python -m pip install bota
python -m bota create-ip
```

```bash
curl -sL https://raw.githubusercontent.com/omkarcloud/botasaurus/master/vm-scripts/install-bota.sh | bash
```

```bash
python3 -m bota install-ui-scraper --repo-url https://github.com/omkarcloud/botasaurus-starter
```

## VM — UI Scraper Headful Browser

```python
@browser(enable_xvfb_virtual_display=True)
```

## VM — UI Scraper Logs

```bash
journalctl -u backend.service -b
```

## VM — Delete Static IP

```bash
python -m bota delete-ip
```

```bash
python -m bota delete-all-ips
```
