---
name: geocode-list
description: Geocode a list of addresses with the Geloky tools, 50 per batch_geocode call, after checking the API wallet with account_balance and stating the cost. Use when the user wants latitude and longitude for several addresses, pasted in the chat or in a CSV or spreadsheet file.
---

# Geocode a list of addresses

Every lookup is paid from the user's Geloky API wallet: 0.001 USD per address sent, found or not. Send each address
once, and only addresses that need coordinates.

## 1. Collect the addresses

- Pasted in the chat: one address per line.
- In a file: read it and find the address. When it is split across columns (street, city, state or region, postal
  code, country), join them with ", " in that order. Keep every row, in its original order.
- A spreadsheet such as .xlsx: read it with a library that is already installed, or ask the user to save it as CSV.
- If the rows leave out the city or the country and the user has said which it is, add it to each address. Matches
  are better with them.

## 2. Clean the list

- Trim spaces and leave out empty rows: an empty address makes the whole call fail.
- Send each distinct address once, and copy its result to every row that has it.
- Addresses longer than 500 characters are cut to 500.

## 3. Check the wallet and the cost

- Call `account_balance` first. It is free.
- The cost is 0.001 USD per distinct address, or 0.002 USD with `extra_columns`.
- A call takes up to 50 addresses, and it is refused at no charge unless the wallet covers all of it.
- If the wallet doesn't cover the whole list, say how many addresses it covers and that the wallet can be topped up
  at the `top_up_url` from `account_balance`. Ask whether to geocode that many now or wait.
- Before more than 500 addresses (more than 10 calls), tell the user the number of addresses, the cost, the balance
  and the number of calls, and wait for a yes.

## 4. Geocode

- One address: `geocode`. Several: `batch_geocode`, with up to 50 in `addresses`. Make one call at a time, in order.
- Set `extra_columns` to true only when the user asks for the time zone or, in the US, the county, census tract,
  block group or congressional district. It doubles the cost.
- Each result has `input`, `found`, `address` (the address matched), `latitude` and `longitude`, in the order sent.
  Each call also returns its `cost_usd` and the `balance_usd` left.
- If a call is refused because of the wallet, stop. Tell the user how many addresses are done and how many are
  left; the refused call cost nothing.

## 5. Give the results

- From a file: write a new file next to it, such as `customers-geocoded.csv`, with every original column and row plus
  `latitude`, `longitude` and `matched_address`, empty where nothing was found. Don't change the original file
  unless the user asks.
- From the chat: a table of address, latitude, longitude and matched address.
- Then report how many were found and not found, the total cost (the sum of `cost_usd`) and the balance left.
- List the addresses not found, up to 20, with what may fix each: a missing city, postal code or country, or a typo.
  Sending a fixed address costs 0.001 USD again, so ask first.
- When a matched address names only a city or a postal code, the point is in that area, not at the building. Point
  these rows out.

A list of latitude/longitude points that needs street addresses takes the same steps with `batch_reverse_geocode`,
which takes up to 50 `points`, each as {latitude, longitude}.
