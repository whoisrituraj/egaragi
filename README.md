# EGARAGI · Designing an automotive marketplace around driver needs

**UAE automotive marketplace · 15-person team · 15,000 to 32,000 monthly active users in five months**  
[Rituraj Srivastava](https://github.com/whoisrituraj) · [LinkedIn](https://www.linkedin.com/in/whoisrituraj/)

A buyer might spend days comparing cars. A stranded driver needs to know whether help is on the way. Both use EGARAGI, but a longer session means very different things in those two situations.

That distinction shaped how I looked at the marketplace. For each journey, I wanted to know **what the driver needed to do next, where they stopped, and whether a provider could act on their request.**

## My role

As **Senior Project Manager** at EGARAGI (through December 2026), I reported to the founder, owned the roadmap and sprint priorities, and led a 15-person team across product, engineering, design, QA, marketing and operations. I also developed partnerships across seven service categories, including motor insurance with ESANAD and roadside assistance with TRUXX.

### How I framed the roadmap

For the team, a single engagement target would have made two very different journeys look alike. I prioritized onboarding and service inquiries, while tracking valuations separately. That gave engineering and operations distinct questions to investigate. Did the driver finish the request? Could the partner respond?

The next decision I would make depends on that split. If requests stall before submission, I would simplify the form. If completed requests sit unanswered, I would work with partners on response times before buying more traffic.

## EGARAGI in pictures

### Website

![EGARAGI UAE homepage with buy and rent tabs, filters for make, emirate and budget, and shortcuts to automotive services](egaragi-website.png)

Buyers can narrow their search by make, emirate and budget. Drivers looking for a rental, spare parts, financing or an auction can go straight to those categories from the same page.

### Mobile app

<p align="center">
<img src="v158-cover.jpg" width="30%" alt="EGARAGI automotive marketplace cover"> &nbsp;
<img src="v158-marketplace.jpg" width="30%" alt="Marketplace home with service categories and recent listings"> &nbsp;
<img src="v158-roadside.jpg" width="30%" alt="Roadside assistance map with pickup and destination in Dubai">
</p>

*Version 1.5.8 promotional screenshots. Select an image to see it at full size.*

<details>
<summary><strong>Buying, selling and bidding</strong> · 4 screens</summary>

A seller starts by choosing what to list. A buyer can compare asking prices, check monthly payments or join a live auction. Each path calls for a different measure of progress, from a published ad to a valid bid.

<p align="center">
<img src="v158-place-ad.jpg" width="22%" alt="Category selection for a new vehicle or number plate ad"> &nbsp;
<img src="v158-buy-sell.jpg" width="22%" alt="Cars for sale with price, mileage and location"> &nbsp;
<img src="v158-financing.jpg" width="22%" alt="Vehicle listings with financing terms and estimated installments"> &nbsp;
<img src="v158-auctions.jpg" width="22%" alt="Live car auctions with options to join">
</p>

</details>

<details>
<summary><strong>Rentals, insurance and maintenance</strong> · 3 screens</summary>

A rental customer can compare daily and monthly rates alongside mileage limits. An insurance customer needs to see whether a quote has arrived. A driver looking for a garage needs to know which one is open nearby.

<p align="center">
<img src="v158-rentals.jpg" width="30%" alt="Rental listings with daily and monthly prices and mileage limits"> &nbsp;
<img src="v158-insurance.jpg" width="30%" alt="Insurance requests with pending and received quotes"> &nbsp;
<img src="v158-garages.jpg" width="30%" alt="Garages with opening hours and neighborhoods">
</p>

</details>

<details>
<summary><strong>Spare parts, shipping and moving</strong> · 3 screens</summary>

These directories share a layout so drivers can compare location and opening hours across categories. I’d look at how often a search leads to contact with an available provider.

<p align="center">
<img src="v158-spare-parts.jpg" width="30%" alt="Spare parts suppliers with opening hours"> &nbsp;
<img src="v158-shipping.jpg" width="30%" alt="Car shipping companies with locations and availability"> &nbsp;
<img src="v158-movers.jpg" width="30%" alt="Movers and packers with availability and favorites">
</p>

</details>

## A decision about what to count

Drivers used our car and plate valuation tools about **3,300 times a month**. It would have been easy to put those interactions and service inquiries into one demand figure. I kept them separate. A driver who leaves after getting a useful estimate may have finished the job. A partner still has nobody to call.

<p align="center">
<img src="marketplace.webp" width="28%" alt="EGARAGI marketplace with valuation shortcuts below the service categories"> &nbsp;
<img src="car.png" width="28%" alt="Car valuation asks for brand, model, year and mileage"> &nbsp;
<img src="plate.png" width="28%" alt="Plate valuation asks for emirate, digit count and number">
</p>

*Marketplace overview from EGARAGI’s product imagery. The two valuation screens are captures of the Flutter app rendered in a test environment.*

### How I’d choose the next sprint

| Driver’s goal | Signal I’d use | Decision it would inform |
| --- | --- | --- |
| Get a price estimate | Share of valuation starts that return an estimate | Fix missing model or plate options before adding another prompt. |
| Find a service provider | Share of inquiries a partner can act on | If partners keep chasing missing details, improve the request form before buying more traffic. |
| Get help on the road | Time from request to provider acceptance, including the share never accepted | If requests go unanswered, address coverage ahead of discovery. |

**The trade-off.** A prompt to contact a seller could generate leads at the cost of a slower valuation. I’d test an optional action *after* showing the estimate. I’d keep it only if actionable inquiries per valuation start rose without reducing the share of drivers who got an estimate.

## What drivers can do

Features vary by app version and market. The last column lists proposed measures for each journey.

| Driver goal | App experience | How I’d measure success |
| --- | --- | --- |
| Find or sell a vehicle | Search and filter cars, bikes, trucks and number plates. Save listings, view seller profiles, post an ad or manage existing ads. | Share of listing viewers who contact a seller |
| Assess value and bid | Check car or number plate valuations, browse auctions, place bids and review bidding history and wins. | Share of eligible auction viewers who place a valid bid |
| Find a car with financing | Filter vehicle listings for financing availability and open the relevant details while browsing. | Financing inquiries per interested buyer |
| Arrange insurance | Add vehicle and driver details, upload documents, track a request and review quotes. | Share of submitted requests that receive a quote, plus time to first quote |
| Book a mobile service | Choose a service such as an oil change or battery service, review pricing, select a location and time, and follow the order through billing and payment. | Completed jobs per booking, alongside cancellations |
| Request roadside recovery | Set pickup and drop-off locations, search for a driver and track the recovery request. | Time to a driver match and share of requests completed |

The marketplace also includes rentals, garages, spare parts, vehicle shipping and moving services. I’d look at repeat use of these services between vehicle purchases.

## Three product decisions worth examining

### Where should financing appear?

One version gives car loans a separate destination. Another brings financing availability into the Buy & Sell results. The second approach lets a buyer ask “Which of these cars can I finance?” without switching to a separate loan search.

I’d compare inquiries per buyer across both paths and watch how often the filter returns no cars. A filter that narrows the inventory too far can make a useful marketplace look empty.

### What should change between markets?

The app includes country-specific checks for actions such as posting an ad or requesting a valuation. A driver may be able to browse a category even when a particular action is unavailable locally.

I’d show availability before someone fills in a form. I’d measure how often people reach an unavailable action and check whether earlier guidance reduces abandoned requests without reducing useful browsing.

### When does a booking count as a success?

The mobile service experience separates open, completed and cancelled orders. That distinction matters when evaluating a change to booking. A shorter form might increase submissions while leaving providers without enough information to complete the job.

I’d test a short review step showing the service, price, location and appointment time. The primary measure would be **completed jobs per booking started**. I’d also track cancellations and requests for clarification.

## How I set priorities

I used GA4, Firebase and Amplitude to examine the steps from installation to registration and service inquiry, then compared retention after 1, 7 and 30 days. I used those findings to prioritize onboarding and lead conversion work with the team.

For example, drivers used the car and number plate valuation tools about **3,300 times a month**. A valuation can answer a driver’s question in one visit. I counted that usage separately from requests sent to a partner.

## What changed

| Metric | Starting value | Ending value | Change |
| --- | ---: | ---: | ---: |
| Monthly active users | 15,000 | 32,000 | +113% |
| Monthly service leads | 212 | 329 | +55% |
| Google Ads cost per install | AED 5.90 | AED 2.94 | −50% |

Percentages are rounded. The five-month period applies to monthly active users.

The team generated **117 more service leads per month**. These are marketplace-wide results. They don’t establish the impact of any individual feature or tell us how many leads became completed jobs.

---

[Worked example of a service funnel](https://github.com/whoisrituraj/product-management-playbook#2-metric-tree) · [Sample prioritization and roadmap](https://github.com/whoisrituraj/product-management-playbook#3-rice-prioritization)

[Back to my portfolio](https://github.com/whoisrituraj) · [Subscription growth at SwoshsVPN](https://github.com/whoisrituraj/swoshsvpn) · [Parivar Mitra](https://github.com/whoisrituraj/parivar-mitra-android)
