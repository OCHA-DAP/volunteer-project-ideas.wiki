[<img align="left" src="https://github.com/OCHA-DAP/google-summer-of-code/raw/main/images/centre.png"/>](https://centre.humdata.org/)

### Centre for Humanitarian Data
The Centre for Humanitarian Data is focused on increasing the use and impact of data in the humanitarian sector. Our vision is to create a future where all people involved in a humanitarian situation have access to the data they need, when and how they need it, to make responsible and informed decisions.

***

[<img align="right" src="https://github.com/OCHA-DAP/google-summer-of-code/raw/main/images/GSOC.png"/>](https://g.co/gsoc)

## Project Ideas for the Google Summer of Code

Below we outline some projects that can be attempted for the Google Summer of Code. Completion of these projects will bring benefits not just to the our work but more widely to the humanitarian community. They have been chosen to be as self contained as possible. If you have questions, please feel free to reach out to our mentors on ...

#### Phonetic Name Matching of Administrative Names

Information managers and others who need to use humanitarian data have historically faced issues in obtaining it in a usable form. Although there have been improvements in recent years, one problem that still arises is how to handle datasets where data about administrative areas has not been standardised. This was a significant challenge for the Centre's groundbreaking [COVID-19 Data Explorer](https://data.humdata.org/visualization/covid19-humanitarian-operations/) which brings together 58 datasets covering 63 countries and overlays the data on to a map.

[<img src="https://github.com/OCHA-DAP/google-summer-of-code/raw/main/images/coviddataexplorer.gif"/>](https://data.humdata.org/visualization/covid19-humanitarian-operations/)

For that visual, a simple phonetic name matcher was implemented as part of the [HDX Python Country](https://github.com/OCHA-DAP/hdx-python-country) library. It uses the open source [pyphonetics](https://pypi.org/project/pyphonetics/) library which was chosen simply because it was easy to get working.

The idea for this project would be to try alternative algorithms to see if there are any that work better. This could involve writing an algorithm from scratch or building on existing libraries like [abydos](https://pypi.org/project/abydos/).

Given this [base data](https://github.com/OCHA-DAP/google-summer-of-code/blob/main/data/admin_data.yaml), try to see how to match "Admin1" names from [this real world data](https://github.com/OCHA-DAP/google-summer-of-code/raw/main/data/Vaccine%20coverage%20at%20subnational%20level%20-%20Data.csv).

The main skills required are Python programming. Expertise in phonetic name matching is desirable. This project would suit someone interested in data engineering or data science.

#### Current and historic exchange rate conversion

Surprisingly there are limited options available for Python exchange rate conversion libraries and often subscriptions to commercial services are needed in order to obtain historic rates. Typically they are aimed at the financial industry rather than humanitarians and hence offer granularity beyond what is needed in the humanitarian space at fees that smaller organisations would not be able to afford (and which waste donors' money for larger organisations who can). 

The objective of this project is to write an exchange rate conversion library with suitable methods like:

```
get_current_rate(currency: str)
get_historic_rate(currency: str, date: datetime)
```

`currency` should be an ISO3 currency code like GBP (UK currency) or AFN (Afghan currency). Where a date falls between the available data, interpolation is needed.

The source of information for that library should be a public source such as the [US Treasury](https://fiscaldata.treasury.gov/datasets/treasury-reporting-rates-exchange/treasury-reporting-rates-of-exchange) or [IMF](https://www.imf.org/external/np/fin/data/param_rms_mth.aspx). The difficulty is that they will often not include the ISO3 code and a further complication is that sometimes countries change their currency.

The first part of the project is to assess the available sources to see which is most suitable. Subsequently, cleaning and transformation of the data is needed. One question is if this happens within the library or if there needs to be a separate process running, for example daily on GitHub Actions, to prepare the data the library needs. The last part is the implementation of the library itself (including any interpolation).

The main skills required are Python programming. Expertise in finance would be helpful. This project would suit someone interested in data engineering or data science.
