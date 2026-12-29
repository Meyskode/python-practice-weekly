solar_buildings = [
    {"name": "Polinema Main Hall", "city": "Malang", "panels": 120, "daily_kwh": 180.5},
    {"name": "Freiburg City Library", "city": "Freiburg", "panels": 340, "daily_kwh": 510.0},
    {"name": "Jakarta Bus Terminal", "city": "Jakarta", "panels": 210, "daily_kwh": 315.2},
    {"name": "Lumajang Health Clinic", "city": "Lumajang", "panels": 45, "daily_kwh": 68.0},
    {"name": "Berlin Eco Office", "city": "Berlin", "panels": 290, "daily_kwh": 420.8},
]

def total_panels(buildings):
    total = 0
    for item in buildings:
        total += item["panels"]
    return total

def big_solar_sites(buildings, min_kwh):
    build = []
    for b in buildings:
        if b["daily_kwh"] > min_kwh:
            build.append(b["name"])
    return build

def energy_rating(kwh):
    if kwh >= 400:
        return "high output"
    elif kwh >= 150:
        return "medium output"
    else:
        return "low output"

print("Total Solar Panels:", total_panels(solar_buildings))
print("Sites > 300 kWh:", big_solar_sites(solar_buildings, 300))
print("\nBuilding Ratings:")
for b in solar_buildings:
    print(f"- {b['name']} ({b['city']}): {energy_rating(b['daily_kwh'])}")
