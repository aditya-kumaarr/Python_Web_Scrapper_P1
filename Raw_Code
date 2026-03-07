from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.options import Options
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from webdriver_manager.chrome import ChromeDriverManager
import time
import re
import csv
import os
import random

PINCODE = "560068"

# =====================================================
# CF NAME | LINK
# =====================================================
PRODUCTS = [
("Washing Machine - FA - Top Load","https://www.furlenco.com/rent/products/top-load-washing-machine-6kg-263-rent"),
("Washing Machine - FA - Front Load","https://www.furlenco.com/rent/products/appliance-washing-machine-front-load---8kg-4988-rent"),
("Refrigerator - Single Door","https://www.furlenco.com/rent/products/refrigerator-(181-190-l)-261-rent"),
("Washing Machine Semi Automatic","https://www.furlenco.com/rent/products/semi-automatic-washing-machine-4254-rent"),
("Refrigerator - Double Door","https://www.furlenco.com/rent/products/double-door-refrigerator-266-rent"),
("Athena Coffee Table","https://www.furlenco.com/rent/products/pico-center-table-novo-197-rent"),
("Hugo Queen Bed","https://www.furlenco.com/rent/products/sol-queen-bed-3622-rent"),
("Ergonomic Chair","https://www.furlenco.com/rent/products/mono-mid-back-office-chair-with-mesh-back---fixed-arms-in-black-color-4394-rent"),
("Athena Single Seater Sofa","https://www.furlenco.com/rent/products/noah-fabric-1-seater-sofa-in-forest-brown-color-4646-rent"),
("Mattress Queen Memory Foam 78x60x6","https://www.furlenco.com/rent/products/mattress-premium-foam-queen-size-(78-x-60-x-6-inches)-48-rent"),
("Belle Queen Bed","https://www.furlenco.com/rent/products/sol-queen-bed-3622-rent"),
("Alexa Bedside Table","https://www.furlenco.com/rent/products/taki-solid-wood-bedside-table-in-timeless-teak-finish-4507-rent"),
("Belle Bedside Table","https://www.furlenco.com/rent/products/taki-solid-wood-bedside-table-in-timeless-teak-finish-4507-rent"),
("Alexa Queen Bed","https://www.furlenco.com/rent/products/sol-queen-bed-3622-rent"),
("Hugo 1 Seater Sofa - Blue","https://www.furlenco.com/rent/products/maximus-fabric-1-seater-sofa-in-grey-color-4461-rent"),
("Vesta King Bed","https://www.furlenco.com/rent/products/mojave-king-bed-3820-rent"),
("Hugo 3 Seater Sofa","https://www.furlenco.com/rent/products/vive-3-seater-cinnamon-110-rent"),
("Alexa Study Table","https://www.furlenco.com/rent/products/vitello-study-table-215-rent"),
("Erica 3 Seater Sofa","https://www.furlenco.com/rent/products/vive-3-seater-turquoise-119-rent"),
("Erica 1 Seater Sofa","https://www.furlenco.com/rent/products/noah-fabric-1-seater-sofa-turquoise-4044-rent"),
("Hugo Study - Table","https://www.furlenco.com/rent/products/vitello-study-table-215-rent"),
("Siesta Queen Bed","https://www.furlenco.com/rent/products/mojave-upholstered-solid-wood-queen-bed-in-timeless-teak-finish-4716-rent"),
("Siesta King Bed","https://www.furlenco.com/rent/products/mojave-king-bed-3820-rent"),
("Olivix King Bed","https://www.furlenco.com/rent/products/haimish-king-bed-17-rent"),
("Hugo Solid Wood Sofa Cum Bed with 4 Inches Mattress",""),
("Alexa Study Table with Ergonomic Chair","https://www.furlenco.com/rent/products/nauka-workstation-3770-rent"),
("Hugo Upholstered Sofa Set in Livid Color","https://www.furlenco.com/rent/products/noah-fabric-3-1-1-sofa-set-in-shell-grey-color-5118-rent"),
("Belle Solid Wood Queen Size Double Bed with Storage","https://www.furlenco.com/rent/products/mojave-solid-wood-box-storage-queen-bed-in-timeless-teak-finish-4535-rent"),
("Alexa Solid Wood Queen Size Double Bed with 4 Inches Mattress",""),
("Hugo Study Table with Ergonomic Chair","https://www.furlenco.com/rent/products/nauka-workstation-3770-rent"),
("Vesta Solid Wood King Size Double Bed with Storage","https://www.furlenco.com/rent/products/mojave-solid-wood-box-storage-queen-bed-in-timeless-teak-finish-4535-rent"),
("Erica Upholstered 5 Seater Sofa Set","https://www.furlenco.com/rent/products/vive-five-seater-magic-blue-314-rent"),
("Athena Solid Wood 5 Seater Sofa Set",""),
("Fridge and Washing Machine Combo","https://www.furlenco.com/rent/products/refrigerator-washing-machine-combo-279-rent"),
("Alexa 4 Seater Dining Table with 4 Wooden Chairs","https://www.furlenco.com/rent/products/kayra-4-seater-dining-set-3795-rent")
]

# =====================================================
# BROWSER SETUP
# =====================================================
options = Options()
options.add_argument("--start-maximized")
options.add_argument("--disable-blink-features=AutomationControlled")

driver = webdriver.Chrome(
    service=Service(ChromeDriverManager().install()),
    options=options
)

wait = WebDriverWait(driver,40)

# =====================================================
# SET PINCODE
# =====================================================
first_link = next((p[1] for p in PRODUCTS if p[1]), None)

driver.get(first_link)

pincode_input = wait.until(
EC.presence_of_element_located((By.XPATH,"//input[@placeholder='Enter your pincode']"))
)

pincode_input.send_keys(PINCODE)

arrow_button = wait.until(
EC.element_to_be_clickable((By.XPATH,"//input[@placeholder='Enter your pincode']/following::button[1]"))
)

driver.execute_script("arguments[0].click();",arrow_button)

wait.until(
EC.invisibility_of_element_located((By.XPATH,"//input[@placeholder='Enter your pincode']"))
)

time.sleep(5)

# =====================================================
# SCRAPE PRODUCTS
# =====================================================
results=[]

for cf_name,link in PRODUCTS:

    fur_name=""
    price=""

    if link:

        try:

            driver.get(link)

            time.sleep(random.uniform(3,6))

            driver.execute_script("window.scrollTo(0,700);")

            time.sleep(2)

            page_source = driver.page_source

            price_match=re.search(r'₹\s?([\d,]+)',page_source)

            if price_match:
                price=int(price_match.group(1).replace(",",""))

            fur_name = driver.title.split("|")[0].strip()

        except Exception as e:

            print("⚠ Failed:",link)
            print(e)

    results.append([cf_name,fur_name,price,link])

    print("Processed:",cf_name)

# =====================================================
# SAVE CSV
# =====================================================
file_path=os.path.join(os.path.expanduser("~"),"Downloads","CF_vs_Furlenco.csv")

with open(file_path,"w",newline="",encoding="utf-8") as f:

    writer=csv.writer(f)

    writer.writerow(["CF_NAME","FUR_NAME","PRICE","LINK"])

    writer.writerows(results)

print("\n✅ CSV Saved:",file_path)

driver.quit()
