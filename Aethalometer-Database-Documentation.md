# Aethalometer Database Documentation

## Overview

This SQLite database contains processed aethalometer data from two monitoring sites, providing high-resolution (1-minute) atmospheric black carbon measurements over a 2+ year period.

### Database Statistics
- **Total Records**: 1,566,318
- **Monitoring Sites**: 2 (Jacros and Pasadena)
- **Date Range**: April 12, 2022 to August 20, 2024
- **Database Size**: 914.7 MB
- **Temporal Resolution**: 1-minute intervals
- **Data Compression**: ~38% reduction from original CSV files (1.2GB+ → 914.7MB)

## Table Schema

### Main Table: `aethalometer_data`

The database contains a single table with 71 columns covering instrument metadata, environmental conditions, and multi-wavelength optical measurements.

#### Primary Identifiers
- `id` (INTEGER, PRIMARY KEY): Auto-incrementing unique identifier
- `serial_number` (TEXT): Instrument serial number (site identifier)
- `time_utc` (DATETIME): Timestamp in UTC
- `datum_id` (INTEGER): Data point identifier
- `session_id` (INTEGER): Measurement session identifier

#### Instrument Configuration
- `data_format_version` (REAL): Data format version
- `firmware_version` (REAL): Instrument firmware version  
- `app_version` (REAL): Application version
- `optical_config` (TEXT): Optical configuration description

#### Location & Time
- `timezone_offset_mins` (INTEGER): Local timezone offset in minutes
- `date_local` (TEXT): Local date (yyyy/MM/dd format)
- `time_local` (TEXT): Local time (hh:mm:ss format)
- `gps_lat_ddmm_mmmmm` (REAL): GPS latitude (ddmm.mmmmm format)
- `gps_long_dddmm_mmmmm` (REAL): GPS longitude (dddmm.mmmmm format)
- `gps_speed_km_h` (REAL): GPS speed in km/h
- `gps_sat_count` (INTEGER): Number of GPS satellites

#### Instrument Status
- `timebase_s` (REAL): Timebase in seconds
- `status` (INTEGER): Instrument status code
- `battery_remaining_pct` (REAL): Battery remaining percentage
- `tape_position` (INTEGER): Filter tape position
- `readable_status` (TEXT): Human-readable status description

#### Motion & Orientation
- `accel_x` (REAL): X-axis acceleration
- `accel_y` (REAL): Y-axis acceleration  
- `accel_z` (REAL): Z-axis acceleration

#### Flow System
- `flow_setpoint_ml_min` (REAL): Target flow rate (mL/min)
- `flow_total_ml_min` (REAL): Total flow rate (mL/min)
- `flow1_ml_min` (REAL): Flow channel 1 (mL/min)
- `flow2_ml_min` (REAL): Flow channel 2 (mL/min)

#### Environmental Conditions
- `sample_temp_c` (REAL): Sample temperature (°C)
- `sample_rh_pct` (REAL): Sample relative humidity (%)
- `sample_dewpoint_temp` (REAL): Sample dewpoint temperature (°C)
- `internal_pressure_pa` (REAL): Internal pressure (Pa)
- `internal_temp_c` (REAL): Internal temperature (°C)

#### Optical Measurements (5 Wavelengths)

Each wavelength has 6 sensor measurements and 3 black carbon calculations:

**UV Wavelength**
- `uv_sen1`, `uv_sen2` (REAL): Sensor readings
- `uv_ref` (REAL): Reference measurement
- `uv_atn1`, `uv_atn2` (REAL): Attenuation measurements
- `uv_k` (REAL): Attenuation coefficient
- `uv_bc1`, `uv_bc2`, `uv_bcc` (REAL): Black carbon concentrations

**Blue Wavelength**
- `blue_sen1`, `blue_sen2`, `blue_ref` (REAL): Sensor and reference
- `blue_atn1`, `blue_atn2`, `blue_k` (REAL): Attenuation measurements
- `blue_bc1`, `blue_bc2`, `blue_bcc` (REAL): Black carbon concentrations

**Green Wavelength**
- `green_sen1`, `green_sen2`, `green_ref` (REAL): Sensor and reference
- `green_atn1`, `green_atn2`, `green_k` (REAL): Attenuation measurements
- `green_bc1`, `green_bc2`, `green_bcc` (REAL): Black carbon concentrations

**Red Wavelength**
- `red_sen1`, `red_sen2`, `red_ref` (REAL): Sensor and reference
- `red_atn1`, `red_atn2`, `red_k` (REAL): Attenuation measurements
- `red_bc1`, `red_bc2`, `red_bcc` (REAL): Black carbon concentrations

**Infrared (IR) Wavelength**
- `ir_sen1`, `ir_sen2`, `ir_ref` (REAL): Sensor and reference
- `ir_atn1`, `ir_atn2`, `ir_k` (REAL): Attenuation measurements
- `ir_bc1`, `ir_bc2`, `ir_bcc` (REAL): Black carbon concentrations

## Database Indexes

The following indexes are created for optimized query performance:

- `idx_time_utc`: Fast time-based filtering
- `idx_serial_time`: Efficient site + time queries
- `idx_date_local`: Local date filtering
- `idx_serial_number`: Site-specific queries

## Common Query Examples

### Basic Data Exploration

```sql
-- Check data availability by site
SELECT 
    serial_number,
    COUNT(*) as record_count,
    MIN(time_utc) as first_measurement,
    MAX(time_utc) as last_measurement,
    ROUND((julianday(MAX(time_utc)) - julianday(MIN(time_utc))) * 24 * 60) as total_minutes
FROM aethalometer_data 
GROUP BY serial_number;

-- Data quality check - count missing values
SELECT 
    COUNT(*) as total_records,
    COUNT(uv_bc1) as uv_bc1_valid,
    COUNT(blue_bc1) as blue_bc1_valid,
    COUNT(sample_temp_c) as temp_valid
FROM aethalometer_data;
```

### Time Series Analysis

```sql
-- Hourly averages for a specific day
SELECT 
    serial_number,
    strftime('%H', time_utc) as hour,
    AVG(uv_bc1) as avg_uv_bc,
    AVG(blue_bc1) as avg_blue_bc,
    AVG(sample_temp_c) as avg_temp,
    COUNT(*) as measurements
FROM aethalometer_data 
WHERE date(time_utc) = '2023-07-15'
GROUP BY serial_number, hour
ORDER BY serial_number, hour;

-- Daily averages over time period
SELECT 
    serial_number,
    date(time_utc) as measurement_date,
    AVG(uv_bc1) as daily_avg_uv_bc,
    STDEV(uv_bc1) as daily_std_uv_bc,
    MIN(uv_bc1) as daily_min_uv_bc,
    MAX(uv_bc1) as daily_max_uv_bc,
    COUNT(*) as measurements_per_day
FROM aethalometer_data 
WHERE time_utc BETWEEN '2023-06-01' AND '2023-06-30'
GROUP BY serial_number, date(time_utc)
ORDER BY serial_number, measurement_date;
```

### Multi-Wavelength Analysis

```sql
-- Compare black carbon concentrations across wavelengths
SELECT 
    serial_number,
    date(time_utc) as measurement_date,
    AVG(uv_bc1) as avg_uv_bc,
    AVG(blue_bc1) as avg_blue_bc,
    AVG(green_bc1) as avg_green_bc,
    AVG(red_bc1) as avg_red_bc,
    AVG(ir_bc1) as avg_ir_bc
FROM aethalometer_data 
WHERE time_utc >= '2023-01-01'
GROUP BY serial_number, date(time_utc)
ORDER BY serial_number, measurement_date;

-- Wavelength-dependent absorption (Ångström exponent analysis)
SELECT 
    serial_number,
    time_utc,
    uv_bc1, blue_bc1, green_bc1, red_bc1, ir_bc1,
    -- Calculate ratios for source apportionment
    CASE WHEN ir_bc1 > 0 THEN uv_bc1/ir_bc1 ELSE NULL END as uv_ir_ratio,
    CASE WHEN ir_bc1 > 0 THEN blue_bc1/ir_bc1 ELSE NULL END as blue_ir_ratio
FROM aethalometer_data 
WHERE time_utc BETWEEN '2023-07-01 12:00:00' AND '2023-07-01 18:00:00'
  AND uv_bc1 IS NOT NULL 
  AND ir_bc1 > 0
ORDER BY serial_number, time_utc;
```

### Site Comparison

```sql
-- Compare average concentrations between sites
SELECT 
    'Overall Average' as period,
    serial_number,
    ROUND(AVG(uv_bc1), 3) as avg_uv_bc,
    ROUND(AVG(blue_bc1), 3) as avg_blue_bc,
    ROUND(AVG(sample_temp_c), 1) as avg_temp,
    COUNT(*) as total_measurements
FROM aethalometer_data 
GROUP BY serial_number

UNION ALL

-- Seasonal comparison (example for summer months)
SELECT 
    'Summer 2023' as period,
    serial_number,
    ROUND(AVG(uv_bc1), 3) as avg_uv_bc,
    ROUND(AVG(blue_bc1), 3) as avg_blue_bc,
    ROUND(AVG(sample_temp_c), 1) as avg_temp,
    COUNT(*) as total_measurements
FROM aethalometer_data 
WHERE time_utc BETWEEN '2023-06-01' AND '2023-08-31'
GROUP BY serial_number
ORDER BY period, serial_number;
```

### Environmental Correlations

```sql
-- Temperature vs black carbon relationship
SELECT 
    serial_number,
    ROUND(sample_temp_c, 0) as temp_bin,
    AVG(uv_bc1) as avg_uv_bc,
    COUNT(*) as measurements
FROM aethalometer_data 
WHERE sample_temp_c IS NOT NULL 
  AND uv_bc1 IS NOT NULL
  AND sample_temp_c BETWEEN -10 AND 50
GROUP BY serial_number, ROUND(sample_temp_c, 0)
HAVING COUNT(*) >= 10
ORDER BY serial_number, temp_bin;

-- High pollution episodes (95th percentile)
WITH percentiles AS (
    SELECT 
        serial_number,
        PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY uv_bc1) as p95_uv_bc
    FROM aethalometer_data 
    WHERE uv_bc1 IS NOT NULL
    GROUP BY serial_number
)
SELECT 
    a.serial_number,
    a.time_utc,
    a.uv_bc1,
    a.sample_temp_c,
    a.sample_rh_pct
FROM aethalometer_data a
JOIN percentiles p ON a.serial_number = p.serial_number
WHERE a.uv_bc1 >= p.p95_uv_bc
ORDER BY a.serial_number, a.time_utc;
```

## Data Analysis Best Practices

### Quality Control
1. **Check for missing data**: Many environmental measurements may have NULL values
2. **Validate time continuity**: Look for gaps in the 1-minute time series
3. **Flag outliers**: Identify unrealistic values in BC concentrations
4. **Cross-validate wavelengths**: Compare measurements across different wavelengths for consistency

### Performance Optimization
1. **Use indexes**: Always filter by `time_utc` and `serial_number` when possible
2. **Limit date ranges**: Specify time windows to reduce query execution time
3. **Aggregate first**: Calculate daily/hourly averages before complex analysis
4. **Consider data export**: For intensive analysis, export subsets to pandas/R

### Analysis Considerations
1. **Temporal patterns**: Look for diurnal, weekly, and seasonal cycles
2. **Multi-wavelength analysis**: Use wavelength dependence for source apportionment
3. **Environmental conditions**: Correlate with temperature, humidity, and pressure
4. **Site comparison**: Account for different local sources and meteorology

## Connection Examples

### Python (pandas)
```python
import sqlite3
import pandas as pd

# Connect to database
conn = sqlite3.connect('aethalometer_combined.db')

# Read data for specific analysis
df = pd.read_sql_query("""
    SELECT time_utc, serial_number, uv_bc1, blue_bc1, sample_temp_c
    FROM aethalometer_data 
    WHERE time_utc >= '2023-07-01' 
    AND time_utc < '2023-08-01'
    ORDER BY serial_number, time_utc
""", conn)

# Convert time_utc to datetime
df['time_utc'] = pd.to_datetime(df['time_utc'])

conn.close()
```

### R
```r
library(RSQLite)
library(DBI)

# Connect to database
con <- dbConnect(SQLite(), "aethalometer_combined.db")

# Query data
df <- dbGetQuery(con, "
    SELECT time_utc, serial_number, uv_bc1, blue_bc1, sample_temp_c
    FROM aethalometer_data 
    WHERE date(time_utc) = '2023-07-15'
    ORDER BY serial_number, time_utc
")

# Convert time column
df$time_utc <- as.POSIXct(df$time_utc, tz="UTC")

dbDisconnect(con)
```

## File Information

- **Database File**: `aethalometer_combined.db`
- **Original Data Sources**: 
  - Jacros_MA350_1-min_2022-2024_Cleaned.csv
  - Pasadena_MA350_1-min_2023-2024_Cleaned.csv
- **Creation Date**: [Current date]
- **Total Size**: 914.7 MB
- **Recommended Tools**: SQLite browser, Python pandas, R, or any SQL-compatible software

---

*This database provides a powerful foundation for atmospheric black carbon research, enabling efficient analysis of long-term trends, source apportionment studies, and environmental factor correlations.*