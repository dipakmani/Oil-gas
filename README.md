# -----------------------------------------------
# Generate 500,000 synthetic Oil & Gas dataset
# with 30 unique IDs and related columns
# -----------------------------------------------

import pandas as pd
import numpy as np
import random
from faker import Faker

# Initialize Faker
fake = Faker()

# Configuration
num_records = 500_000
num_ids = 30
output_file = "oil_gas_dataset.csv"

# Generate 30 unique IDs
asset_ids = [f"ASSET_{i+1:03d}" for i in range(num_ids)]

# Sample categorical data
equipment_types = ["Drill", "Pump", "Compressor", "Valve", "Pipeline", "Generator"]
locations = ["Offshore Platform A", "Offshore Platform B", "Onshore Facility X", "Onshore Facility Y"]
maintenance_status = ["Operational", "Under Maintenance", "Faulty", "Decommissioned"]
oil_grades = ["Light Sweet", "Medium Sour", "Heavy Sour"]
weather_conditions = ["Clear", "Stormy", "Rainy", "Windy"]

# Generate dataset
data = {
    "AssetID": np.random.choice(asset_ids, size=num_records),
    "AssetName": [fake.company() for _ in range(num_records)],
    "Location": np.random.choice(locations, size=num_records),
    "EquipmentType": np.random.choice(equipment_types, size=num_records),
    "InstallationDate": [fake.date_between(start_date="-20y", end_date="-1y") for _ in range(num_records)],
    "LastMaintenanceDate": [fake.date_between(start_date="-1y", end_date="today") for _ in range(num_records)],
    "Status": np.random.choice(maintenance_status, size=num_records),
    "OilGrade": np.random.choice(oil_grades, size=num_records),
    "DailyOutput_Barrels": np.random.randint(100, 5000, size=num_records),
    "Pressure_PSI": np.round(np.random.uniform(500, 5000, size=num_records), 2),
    "Temperature_C": np.round(np.random.uniform(-20, 120, size=num_records), 2),
    "WeatherCondition": np.random.choice(weather_conditions, size=num_records),
    "SupervisorName": [fake.name() for _ in range(num_records)],
    "InspectionScore": np.random.randint(50, 100, size=num_records),
    "RepairCost_USD": np.round(np.random.uniform(1000, 50000, size=num_records), 2),
    "ProductionLine": np.random.choice(["Line A", "Line B", "Line C"], size=num_records),
    "SafetyIncidentCount": np.random.randint(0, 5, size=num_records),
    "Country": [fake.country() for _ in range(num_records)],
    "Region": [fake.state() for _ in range(num_records)],
    "City": [fake.city() for _ in range(num_records)],
    "Latitude": [fake.latitude() for _ in range(num_records)],
    "Longitude": [fake.longitude() for _ in range(num_records)],
    "InspectionDate": [fake.date_between(start_date="-2y", end_date="today") for _ in range(num_records)],
    "TechnicianName": [fake.name() for _ in range(num_records)],
    "WorkOrderID": [f"WO{random.randint(10000,99999)}" for _ in range(num_records)],
    "MaintenanceType": np.random.choice(["Preventive", "Corrective", "Predictive"], size=num_records),
    "FuelConsumption_Liters": np.round(np.random.uniform(100, 2000, size=num_records), 2),
    "EnergyOutput_MWh": np.round(np.random.uniform(1, 500, size=num_records), 2),
    "Emission_CO2_Tons": np.round(np.random.uniform(0.1, 50, size=num_records), 2)
}

# Create DataFrame
df = pd.DataFrame(data)

# Save to CSV
df.to_csv(output_file, index=False)

print(f"✅ Dataset generated successfully: {output_file}")
print(f"Total records: {len(df)}")
print(f"Unique Asset IDs: {df['AssetID'].nunique()}")
