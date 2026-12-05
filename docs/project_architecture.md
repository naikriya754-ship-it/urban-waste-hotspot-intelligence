# Project Architecture

## 1. Overview

The Urban Waste Hotspot Intelligence platform will combine Computer Vision, Machine Learning, and Geospatial Analysis to identify recurring litter locations and support preventive waste management.

The system will be developed as independent modules and integrated into a single interactive dashboard.

## 2. System Modules

### Module 1: Waste Identification

**Purpose:** Identify visible waste categories from uploaded images.

**Planned approach:**
- Collect and examine suitable waste image datasets.
- Preprocess images.
- Train or fine-tune an appropriate Computer Vision model.
- Identify waste categories such as plastic bottles, wrappers, cups, paper, and other waste.

**Expected output:** Predicted waste categories and approximate detected item counts.

### Module 2: Geospatial Hotspot Analysis

**Purpose:** Identify locations where waste repeatedly accumulates.

**Planned approach:**
- Collect geographical coordinates from reports.
- Organise reports by location and time.
- Apply spatial clustering techniques such as DBSCAN.
- Identify recurring waste hotspots.

**Expected output:** A geographical representation of waste hotspots.

### Module 3: Waste Accumulation Risk Prediction

**Purpose:** Estimate the likelihood of future waste accumulation at a location.

**Potential input features:**
- Previous waste reports.
- Day of the week.
- Time since the last cleanup.
- Previous accumulation frequency.
- Waste categories
