# EGARAGI · Designing an automotive marketplace around driver needs

**Product management case study**  
[Rituraj Srivastava](https://github.com/whoisrituraj) · [LinkedIn](https://www.linkedin.com/in/whoisrituraj/)

A buyer might spend days comparing cars. A stranded driver needs to know whether help is on the way. Both use EGARAGI, but a longer session means very different things in those two situations.

That distinction shaped how I looked at the marketplace. For each journey, I wanted to know **what the driver needed to do next, where they stopped, and whether a provider could act on their request.**

## My role

As **Product & Growth Marketing Manager**, I reported to the founder, owned the roadmap and sprint priorities, and led a 15-person team across product, engineering, design, QA, marketing and operations. I also developed partnerships across seven service categories, including motor insurance with ESANAD and roadside assistance with TRUXX.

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

This public case study describes product behavior and business outcomes. It contains no source code or customer records.
