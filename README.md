# Hotel Booking App

A simple Python command-line application for viewing hotels, checking availability, making bookings, and generating reservation tickets using pandas and CSV storage.

## Features

- Display hotel details from a CSV file.
- Check availability using a hotel ID.
- Book an available hotel and save its updated availability.
- Print a reservation ticket with the customer's name and hotel name.

## Setup and usage

Python 3 is required. Open a terminal in the project folder and run:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

On Windows, activate the environment with `.venv\Scripts\activate` instead.

Enter a hotel ID from the displayed table. If the hotel is available, the app books it, asks for your name, and prints your reservation ticket.

Run the app from the project folder so it can find `hotels.csv`.

## Project files

| File | Purpose |
| --- | --- |
| `main.py` | Hotel booking logic and reservation ticket generation |
| `hotels.csv` | Hotel IDs, names, cities, capacities, and availability |
| `planning.txt` | Initial project notes |
| `requirements.txt` | Python dependency |

## Hotel data

The `available` column uses `yes` for available hotels and `no` for booked hotels. Booking a hotel changes its value to `no` and saves the CSV file. To repeat a demonstration, manually change that hotel's availability back to `yes`.

## Current limitations

This is a learning project. Enter an existing hotel ID; invalid IDs are not yet handled. Each booking marks the entire hotel unavailable, and the app does not track dates, individual rooms, or cancellations. A booking is saved before the customer's name is entered.
