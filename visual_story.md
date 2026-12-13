---
id: litvis

narrative-schemas:
  - ../../lectures/narrative-schemas/project.yml

elm:
  dependencies:
    gicentre/elm-vegalite: latest
    gicentre/tidy: latest
---

@import "../../lectures/css/datavis.less"

```elm {l=hidden}
import Tidy exposing (..)
import VegaLite exposing (..)
```
```elm {l=hidden}
dataUrl : String
dataUrl =
    "https://raw.githubusercontent.com/Rizwana-adgd947/data/refs/heads/main/food_hygiene_rating_data.csv"
```

# Uncovering Food Safety Patterns Across London

{(whoami|}
Rizwana Haque
s230030275
rizwana.haque@city.ac.uk
{|whoami)}

When you dine out or order takeaway, you probably don't think much about the hygiene rating of the establishment. But behind every meal is a complex system of food safety inspections and ratings designed to protect public health. 

This visual exploration reveals the hidden patterns in London's food safety landscape. Where are the hygiene hotspots? Which type of businesses struggle most with food safety? and how did the COVID-19 pandemic reshape the food hygiene landscape? 
Through interactive visualisations, we'll uncover insights that matter not just to public health officials, but to anyone who eats in London.

## Where are London's Food Safety Challenges?
**Research Question 1:** How do food hygiene ratings vary across different boroughs in London, and which areas perform better or worse?

Not all London boroughs are equal when it comes to food safety. Some areas consistently maintain high standards, while others face persistent challenges. Therefore, understanding these geographic patterns is crucial for targeting public health interventions and informing consumer choices.

*Visualisation 1 here.*
```elm {v interactive}
ratingsByBorough : Spec
ratingsByBorough = 
    let 
        trans = 
            transform 
                << filter (fiExpr "isValid(datum.Rating) && isNumber(datum.Rating) && datum.Rating > 0")
                << aggregate [ opAs opMean "Rating" "avgRating" ] [ "LocalAuthorityName" ]
        
        enc = 
            encoding 
                << position X
                    [ pName "avgRating"
                    , pQuant
                    , pTitle "Average Hygiene Rating"
                    , pScale [ scDomain (doNums [ 3, 5 ]) ] 
                    ]
                << position Y
                    [ pName "LocalAuthorityName"
                    , pTitle ""
                    , pSort [ soByField "avgRating" opMean, soDescending ] 
                    ]
                << color
                    [ mName "avgRating"
                    , mQuant
                    , mScale [ scScheme "blues" [] ]
                    , mLegend [ leTitle "Avg Rating" ] 
                    ]
                << tooltips 
                    [ [ tName "LocalAuthorityName", tTitle "Borough" ] 
                    , [ tName "avgRating", tTitle "Average Rating", tFormat ".2f" ]
                    ]
    in
    toVegaLite
        [ width 600
        , height 400
        , dataFromUrl dataUrl [ parse [ ( "Rating", foNum ) ] ]
        , trans []
        , enc []
        , bar []
        , title "Average Food Hygiene Ratings by London Borough" []
        ]
```
              

*key takeaways or insights from visualisation 1 here.*
Looking at this chart, I can see that Newham (the borough in this dataset) has an average rating that clusters around 4-4.5 out of 5. This is actually pretty encouraging as it means most food establishments are maintaining good hygiene standards. However, the fact that the average isn't closer to 5 suggests there's still room for improvement, with some businesses dragging down the overall average. 

## Which Food Businesses Struggle Most with Hygiene?
**Research Question 2:** Is there a relationship between business type and hygiene ratings? 
*Visualisation 2 here.*

Not all food businesses are created equal when it comes to hygiene standards. Knowing which business types do well and which struggle can help target training and inform consumers.

```elm {v interactive}
ratingsByBusinessType : Spec
ratingsByBusinessType =
    let 
        trans = 
            transform 
                << filter (fiExpr "datum.BusinessType != null && isValid(datum.Rating) && isNumber(datum.Rating) && datum.Rating > 0")
                << aggregate [ opAs opCount "" "count" ] [ "BusinessType", "Rating" ]
                << window [ ( [ wiAggregateOp opSum, wiField "count" ], "totalPerType" ) ] [ wiGroupBy [ "BusinessType" ] ]
                << calculateAs "datum.count / datum.totalPerType" "percentage"
                << calculateAs "datum.Rating >= 4 ? datum.percentage : 0" "goodRating"
                << joinAggregate [ opAs opSum "goodRating" "totalGood" ] [ wiGroupBy [ "BusinessType" ] ]
        enc = 
            encoding
                << position X
                    [ pName "percentage"
                    , pQuant
                    , pAxis [ axFormat ".0%" ]
                    , pTitle "Percentage of Establishments"
                    , pStack stNormalize
                    ]
                << position Y
                    [ pName "BusinessType"
                    , pTitle ""
                    , pSort [ soByField "totalGood" opMean, soDescending ]
                    ]
                << color 
                    [ mName "Rating"
                    , mQuant
                    , mScale
                        [ scDomain (doNums [ 0, 1, 2, 3, 4, 5 ])
                        , scRange (raStrs [ "#d73027", "#fc8d59", "#fee08b", "#d9ef8b", "#91cf60", "#1a9850"])
                        ]
                    , mLegend [ leTitle "Rating" ]
                    ]
                << tooltips
                    [ [ tName "BusinessType", tTitle "Business Type" ]
                    , [ tName "Rating", tTitle "Rating", tFormat ".0f" ]
                    , [ tName "percentage", tTitle "Percentage", tFormat ".1%" ]
                    ]
    in 
    toVegaLite
        [ width 700
        , height 450
        , dataFromUrl dataUrl [ parse [ ( "Rating", foNum ) ] ] 
        , trans []
        , enc []
        , bar []
        , title "Distribution of Hygiene Ratings by Business Type" []
        ]
```    
                
*key takeaways or insights from visualisation 2 here.*
This visualisation highlights some interesting patterns. Retailers and supermarkets tend to dominate the top of the chart, with the vast majority earning ratings of 4 or 5. This may be due to larger businesses with more resources and standardised procedures. On the other hand, restaurants, cafes, and especially takeaways show much more variation, with a notable proportion receiving lower ratings.


## How Did COVID-19 Transform Food Safety?
**Research Question 3:** How have food hygiene standards changed over time, particularly following major events like COVID-19?

*Visualisation 3 here.*
```elm {v interactive}
ratingsOverTime : Spec
ratingsOverTime = 
    let
        trans = 
            transform
                << filter (fiExpr "datum.RatingDate != null && isValid(datum.Rating) && isNumber(datum.Rating) && datum.Rating > 0")
                << filter (fiExpr "year(datum.RatingDate) >= 2018 && year(datum.RatingDate) <= 2023")
                << timeUnitAs month "RatingDate" "month"
                << aggregate [ opAs opCount "" "count" ] [ "month", "Rating" ]
        
        enc = 
            encoding
                << position X
                    [ pName "month"
                    , pTemporal
                    , pTitle "Inspection Date"
                    , pAxis [ axFormat "%b %Y", axLabelAngle -45 ]
                    ]
                << position Y
                    [ pName "count"
                    , pQuant
                    , pStack stCenter
                    , pTitle "Number of Inspections"
                    ]
                << color
                    [ mName "Rating"
                    , mQuant
                    , mScale 
                        [ scDomain (doNums [ 0, 1, 2, 3, 4, 5 ])
                        , scRange (raStrs [ "#d73027", "#fc8d59", "#fee08b", "#d9ef8b", "#91cf60", "#1a9850" ])
                        ]
                    , mLegend [ leTitle "Rating" ]
                    ]
                << tooltips
                   [ [ tName "month", tTitle "Month", tFormat "%B %Y", tTemporal ]
                   , [ tName "Rating", tTitle "Rating", tFormat ".0f" ]
                   , [ tName "count", tTitle "Inspections" ]
                   ]
        
        annotationRule =
            let
                ruleEnc =
                    encoding
                        << position X [ pDatum (dt [ dtYear 2020, dtMonth Mar, dtDate 23 ]), pTemporal ]
                        << color [ mStr "#666" ]
            in
            asSpec [ ruleEnc [], rule [ maStrokeDash [ 5, 5 ], maSize 2 ] ]
        
        annotationText =
            let
                textEnc =
                    encoding
                        << position X [ pDatum (dt [ dtYear 2020, dtMonth Mar, dtDate 23 ]), pTemporal ]
                        << position Y [ pNum 20 ]
                        << text [ tStr "First UK Lockdown" ]
            in
            asSpec [ textEnc [], textMark [ maAlign haLeft, maDx 10, maSize 10 ] ]
    in
    toVegaLite
        [ width 800
        , height 400
        , dataFromUrl dataUrl [ parse [ ( "RatingDate", foDate "%d/%m/%Y" ), ( "Rating", foNum ) ] ]
        , trans []
        , layer [ asSpec [ enc [], area [ maInterpolate miMonotone ] ], annotationRule, annotationText ]
        , title "Food Hygiene Inspections Over Time (2018-2023)" []
        ]
```
    
        
*key takeaways or insights from visualisation 3 here.*
the temporal analysis reveals an interesting pattern in the dataset. The vast majority of inspections are mostly concentrated in 2012-2013, with inspections activity reaching over 2000 establishments per month during the peak periods. 

One clear trend is the sharp drop in recorded inspections after 2013. Although the chart marks the March 2020 UK lockdown, there is very little data in the years after this, which makes it hard to judge the direct impact of COVID-19 on inspections in Newham. This lack of data may be due to fewer inspections taking placec, changes in how inspections were recorded, or limitations in the time range of the dataset. 


*Final wrap up here.*

This analysis of food safety data from Newham highlights several key trends. The geographic data shows that most areas in Newham have average hygiene ratings between 4 and 4.5 out of 5, suggesting that food hygiene standards across the borough are generally good.
However, when looking at different types of businesses, there is a clear variation. I have noticed that larger businesses such as retailers and supermarkets tend to achieve higher ratings, while smaller businesses like takeaways and cafés show more mixed results.

Although most of the data comes from 2012–2013, it still shows that high hygiene ratings were common during this period, with scores of 4–5 appearing most frequently. The lack of more recent data is a limitation, as having up-to-date inspection records is important for monitoring food safety and spotting potential issues over time.

For customers, this analysis suggests it may be worth paying extra attention to the type of food business when they decide where to eat, as takeaways appear to have more variation in hygiene ratings. From a policy point of view, the results show that regular inspections and easy access to up-to-date hygiene information are important for protecting public health and helping consumers make better choices.

{(references|}

Food Standards Agency (FSA). Food Hygiene Rating Scheme Data. Available at: https://ratings.food.gov.uk/

London Datastore. Food Hygiene Ratings. Available at: https://data.london.gov.uk/

{|references)}
