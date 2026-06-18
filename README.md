[Faire Brand Scraper](https://apify.com/saswave/faire-brand-scraper?fpr=data)

## Faire Brand Scraper (Brand Intelligence & Monitoring Tool)

Extract and monitor brands from Faire.com automatically.

This actor allows you to:

Scrape brand listings

Generate brand URLs for monitoring

Track competitor information

Build wholesale intelligence databases

Designed for brands, agencies, sellers, and data teams watching the wholesale market.

## ✅ Features

#### 🏷 Brand Extraction

Extract complete brand profiles from Faire:

Brand name

Brand token & alias

Description & biography

Country of origin & shipping country

Business identifiers (VAT / tax ID when available)

Lead times

Creation year

Minimum order amount (MOV)

Reorder & first-order minimums

Product count

Discount eligibility

Badges (Vogue, Elle, etc.)

Certifications

Vacation scheduling

Ownership tags (Woman-owned, Eco-friendly, etc.)

Whether brand sells on Amazon

Currency & shop currency

#### 🔗 Brand URL Generator

Automatically generate:

Profile URLs

API endpoints

Monitoring lists

Brand index files for tracking changes

Perfect for:

Continuous monitoring

Price changes

New product detection

Brand launches

#### 📸 Media & Social Data

Extract:

Instagram handle

Videos

Profile image

Logo

Banner images

Brand story images

#### 📊 Commerce Intelligence

Track:

Active product count

Last product creation date

Promotion eligibility

Insiders program participation

Order restrictions

International availability

## Output

```
{
  "token": "b_2w9emw3g5b",
  "token_alias": "aline",
  "is_internal": false,
  "active": true,
  "owner_user_token": "u_5rjyamusm4",
  "name": "A  LINE",
  "short_description": "A  LINE is born with the purpose of questioning fashion, elevating its r...",
  "description": "A  LINE is born with the purpose of questioning fashion, elevating its root values and adapting to the winds of time, technological change and mind-sets. \n \nSet in the centennial savoir-faire that is part of the Portuguese textile industry, creates a wardrobe that is timeless – but never stagnant. \n\nA  LINE represents style reduced to what’s essential, attention to detail and premium & recyclable raw materials that are suitable to sensitive skin. Designs that reflect the current direction that women are following – elegance, maturity, consciousness and self-confidence.\n",
  "url": "https://www.faire.com/api/brand/b_2w9emw3g5b",
  "instagram_handle": "alineclothing_official",
  "minimum_order_amount_cents": 0,
  "first_order_minimum_amount_cents": 0,
  "reorder_minimum_amount_cents": 0,
  "made_in": "PRT",
  "based_in": "PRT",
  "ships_from_country": "PRT",
  "is_eligible_for_insider_subsidy": false,
  "eco_friendly": true,
  "charitable": false,
  "hand_made": false,
  "women_owned": true,
  "organic": false,
  "small_batch": false,
  "sold_on_amazon": false,
  "story_image": {
    "token": "i_sxfde5j38r",
    "width": 1920,
    "height": 1920,
    "sequence": 0,
    "url": "https://cdn.faire.com/fastly/571109e8b65dc4cb097418878b22ab65ec150b155c61e87ec13e33965c0acded.jpeg",
    "tags": [],
    "crop_parameters": []
  },
  "video_url": "https://www.youtube.com/watch?v=41grz0t3zTo",
  "lead_time_days": 14,
  "lower_bound_lead_time_days": 8,
  "upper_bound_lead_time_days": 10,
  "creation_year": 2016,
  "squared_image": {
    "token": "i_7yydyxh97b",
    "width": 2000,
    "height": 3000,
    "sequence": 0,
    "url": "https://cdn.faire.com/fastly/5c1497a1356a3644d672582784e3cac9312ac6541b5fcb9cb851bbd12fce21d9.jpeg",
    "tags": [
      "manual_image_crop:{\"x\":0,\"y\":648,\"width\":2000,\"height\":2000}"
    ],
    "crop_parameters": []
  },
  "accepted_terms": true,
  "hide_chat": false,
  "forbids_online_only_retailers": false,
  "forbids_social_media_only_retailers": false,
  "is_first_order": true,
  "first_order_returns_limit_cents": 100000,
  "zip_code_protection_enabled": false,
  "first_active_at": "2022-01-08 16:00:02",
  "active_products_count": 133,
  "last_product_added_at": "2024-07-11 13:57:22",
  "has_new_products": false,
  "elevate_commission_bps": 0,
  "allows_scheduled_orders": true,
  "is_new": false,
  "override_lead_time_estimates": true,
  "vacation_start_date": "2024-08-14 23:00:00",
  "vacation_end_date": "2024-09-01 22:59:59",
  "vacation_banner_text": "For enquiries email at info@alineclothing.com",
  "federal_tax_info_needed": false,
  "accepts_returns": false,
  "return_orders_discount_bps": 0,
  "brand_reviews_summary": {
    "average_rating": 5,
    "number_of_reviews": 1,
    "review_count_by_rating": {
      "5": 1
    },
    "review_percentage_by_rating": {
      "5": 100
    }
  },
  "version": 3446,
  "created_at": "2019-08-18 19:01:45",
  "shipping_label_printing_preference": "FULL_PAGE",
  "state": "PROFILE_ACTIVATED",
  "owner_first_name": "Denise",
  "banner_image": {
    "token": "i_bmr3yvhf8j",
    "width": 2216,
    "height": 2868,
    "sequence": 0,
    "url": "https://cdn.faire.com/fastly/ec12a4844dab4b89e48026bd8f974ea4920c33e5eaa46dc8e76fafb9f80abf5d.jpeg",
    "tags": [
      "manual_image_crop:{\"x\":0,\"y\":1519,\"width\":2216,\"height\":501}"
    ],
    "crop_parameters": []
  },
  "profile_image": {
    "token": "i_sxfde5j38r",
    "width": 1920,
    "height": 1920,
    "sequence": 0,
    "url": "https://cdn.faire.com/fastly/571109e8b65dc4cb097418878b22ab65ec150b155c61e87ec13e33965c0acded.jpeg",
    "tags": [],
    "crop_parameters": []
  },
  "selected_for_international_best_sellers": false,
  "insider_benefits": {
    "discount_percentage": 0,
    "benefits": []
  },
  "purchase_order_brand_type": "NOT_A_PURCHASE_ORDER_BRAND",
  "force_enable_faire_direct": false,
  "enable_pre_packs": false,
  "logo_image": {
    "token": "i_ntcu4fgrvw",
    "width": 1920,
    "height": 1920,
    "sequence": 0,
    "url": "https://cdn.faire.com/fastly/571109e8b65dc4cb097418878b22ab65ec150b155c61e87ec13e33965c0acded.jpeg",
    "tags": [
      "manual_image_crop:{\"x\":0,\"y\":0,\"width\":1920,\"height\":1920}"
    ],
    "crop_parameters": []
  },
  "minimum_order_amount": {
    "amount_cents": 0,
    "currency": "USD"
  },
  "first_order_minimum_amount": {
    "amount_cents": 0,
    "currency": "USD"
  },
  "reorder_minimum_amount": {
    "amount_cents": 0,
    "currency": "USD"
  },
  "first_order_returns_limit": {
    "amount_cents": 100000,
    "currency": "USD"
  },
  "live_streaming_enabled": false,
  "guaranteed_volume_status": "DEACTIVATED",
  "shipping_time_lower_bound_days": 0,
  "shipping_time_upper_bound_days": 7,
  "estimated_ship_date_formatted": "Get it by <u>Nov 9 - 18, 2024</u>",
  "primary_category": "APPAREL",
  "is_apparel": true,
  "faire_winter_market_apparel_preorder_special_eligibility": false,
  "original_locale_id": "en",
  "currency": "EUR",
  "shop_currency": "EUR",
  "is_highlighted_brand_for_promotional_event": false,
  "size_segment": "SIZE_SEGMENT_1",
  "is_mid_price_point_plus": false,
  "brand_exclusivity_enabled": false,
  "categories": [],
  "deranked_categories": [],
  "images": [],
  "social_media_images": [],
  "badges": [
    {
      "type": "VOGUE",
      "image": {
        "url": "https://cdn.faire.com/res/hszgttpjt/image/upload/Vogue_dfphnz/1506987825.png",
        "tags": [],
        "crop_parameters": []
      }
    },
    {
      "type": "ELLE",
      "image": {
        "url": "https://cdn.faire.com/res/hszgttpjt/image/upload/Elle_rv6u15/1506987820.png",
        "tags": [],
        "crop_parameters": []
      }
    },
    {
      "type": "GLAMOUR",
      "image": {
        "url": "https://cdn.faire.com/res/hszgttpjt/image/upload/Glamour_l9mirg/1506987821.jpg",
        "tags": [],
        "crop_parameters": []
      }
    },
    {
      "type": "MARIE_CLAIRE",
      "image": {
        "url": "https://cdn.faire.com/res/hszgttpjt/image/upload/Marie_Claire_xyewl0/1506987822.png",
        "tags": [],
        "crop_parameters": []
      }
    }
  ],
  "squared_category_images": {},
  "available_terms": [],
  "restricted_states": [],
  "forbidden_states": [],
  "reduced_commission_states": [],
  "restricted_countries": [],
  "restricted_geo_constraints": [],
  "memberships": [],
  "story_images": [
    {
      "token": "i_kxsee7g39u",
      "width": 4032,
      "height": 3024,
      "sequence": 0,
      "url": "https://cdn.faire.com/fastly/9b974885760c6f9154165d261bb1dd2f1d1cd42d9314b4bb1f203ce5d7442092.jpeg",
      "tags": [],
      "crop_parameters": []
    },
    {
      "token": "i_bf4x6292th",
      "width": 1172,
      "height": 1656,
      "sequence": 0,
      "url": "https://cdn.faire.com/fastly/6c730912a7f0ba8cbfa194670eee7608307db55cf4a000353b4e6d03be70a591.png",
      "tags": [],
      "crop_parameters": []
    }
  ],
  "active_brand_promos": [],
  "active_promo_collections": [],
  "order_minimum_overrides": [],
  "minimums": [],
  "certifications": [],
  "business_identifiers": [
    {
      "identifier_type": "LUCID",
      "identifier_value": "DE5470525976714",
      "state": "VALID"
    },
    {
      "identifier_type": "VAT",
      "identifier_value": "515237230",
      "state": "VALID"
    }
  ],
  "tags": [
    {
      "token": "btg_75u3sqrghh",
      "tag": "Eco-friendly",
      "tag_type": "PRACTICES",
      "tag_definition": "ECO_FRIENDLY"
    },
    {
      "token": "btg_w3u6ydhwu9",
      "tag": "Not on Amazon",
      "tag_type": "PRACTICES",
      "tag_definition": "NOT_SOLD_ON_AMAZON"
    },
    {
      "token": "btg_xnzvk9ktkm",
      "tag": "Women owned",
      "tag_type": "IDENTITY",
      "tag_definition": "WOMEN_OWNED"
    }
  ]
}
```

## 🧠 Use cases

This scraper is designed for:

🏪 Wholesale seller prospecting

📊 Market research

🏷 Brand discovery

🔍 Competitive intelligence

🧾 VAT & business verification

📈 Investment scouting

📡 Automated monitoring

🛍 Product sourcing

## ⚡ Performance

Optimized for:

high throughput

minimal bans

stable pagination handling

## 🛟 SUPPORT

Share your runs with the developer team and create issues on error to help us improve actor quality.

You might discover edge case we didn't test yet

We stay available anytime