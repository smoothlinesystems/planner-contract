# Smoothline Planner - the contract

Smoothline Planner is a drag-and-drop planning board for staff and sessions. It works on the system a business
already uses: Salesforce, FileMaker or its own database.

The planner keeps no data of its own. It asks your server for what it needs and sends your server every change.
This repository publishes what it asks: the planner contract, as an OpenAPI 3.1 description.

## What is here

- `openapi.json` - the contract, version 1.5.

## How it works

- One route per operation: `POST {base}/v1/{operation}`, a JSON request and a JSON response.
- Sixteen operations run the planner: settings, staff, session types, places, sessions, placements, participants
  and bookings.
- Five more are optional. Each switches on a feature when your server answers it: skill updates, the price step,
  course changes and change emails.
- Dates are `YYYY-MM-DD`, times `HH:MM`, and ids are strings of your choosing.
- The contract names no platform. Whatever your server can read and write can sit behind it.
- Totals, invoices and payments stay in your system. The only price that travels is one the admin has accepted,
  in the optional price step.

## What the planner does with it

- Shows the week, with a row for each member of staff.
- Creates, moves and edits sessions, one at a time or as a course.
- Places a person in a session with one drag, and checks for clashes first.
- Undo, filters and class lists, in English, French, Italian, Spanish and German.

## Getting the planner

The planner itself is supplied to IT firms by Smoothline Systems, with an example of each operation, contract
tests to run against your server, and a contract server in memory to try it on the first day.

- The planner: https://smoothlineplanner.com/
- How it connects: https://smoothlineplanner.com/how-it-connects.html
- Questions and answers: https://smoothlineplanner.com/questions.html

## Rights

Copyright 2026 Smoothline Systems. You may read this contract and build a server that answers it. The planner
itself is licensed separately.
