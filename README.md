# Bangalore Doctors Web Scraper

A comprehensive, ethical web scraping project that collects doctor information from Practo.com for Bangalore, India. This project demonstrates best practices in web scraping including robots.txt compliance, rate limiting, and structured data extraction.

## Project Overview

This web scraper collects detailed information about medical practitioners in Bangalore, creating a dataset suitable for healthcare analytics, machine learning models, and market research.

### Dataset Created

- **Total Records**: 3,644 doctor entries
- **Unique Doctors**: ~2,100 individuals
- **City Coverage**: Bangalore, India
- **Data Points**: 19 fields per record

## Features

- **Robots.txt Compliant**: Fully respects website scraping guidelines
- **Natural Navigation**: Follows site structure rather than using search APIs
- **JavaScript Support**: Uses Playwright for dynamic content rendering
- **Multi-Location Handling**: Creates separate entries for doctors with multiple clinics
- **Geographic Data**: Extracts coordinates and specific Bangalore localities
- **Ethical Rate Limiting**: 3+ second delays between requests
- **Robust Error Handling**: Graceful failures and retry mechanisms

## Data Fields Collected

The scraper extracts the following information:

| Field | Description | Example |
|-------|-------------|---------|
| entry_id | Unique identifier | 1, 2, 3... |
| name | Doctor's full name | Dr. Rajesh Kumar |
| specialty | Medical specialty | cardiologist, dentist |
| degree | Educational qualifications | MBBS, MD, BDS |
| experience | Full experience text | 15 Years Overall |
| experience_years | Numerical experience | 15 |
| consultation_fee | Fee in INR | 500, 800, 1200 |
| rating | Patient rating (0-5) | 4.5 |
| bangalore_location | Specific area | Koramangala, Indiranagar |
| latitude | GPS coordinate | 12.9352 |
| longitude | GPS coordinate | 77.6245 |
| google_maps_link | Direct map link | http://maps.google.com/... |
| coordinates | Combined lat,long | 12.9352,77.6245 |
| location_index | Location number | 1, 2, 3... |
| source_url | Profile URL | https://practo.com/... |
| scraped_at | Timestamp | 2024-09-04T22:37:02 |
| scraping_session | Session ID | 20240904_223645 |
| created_at | Creation time | 2024-09-05 08:35:42 |
| updated_at | Update time | 2024-09-05 08:35:42 |

## Technology Stack

- **Python 3.8+**: Core programming language
- **Playwright**: Browser automation for JavaScript-heavy pages
- **Scrapy**: Web scraping framework
- **asyncio**: Asynchronous operations
- **Pandas**: Data processing and CSV generation
- **Regular Expressions**: Text parsing and extraction

## Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Internet connection

### Setup Instructions

1. Clone this repository:
```bash
git clone https://github.com/KevinG45/bangalore-doctors-scraper.git
cd bangalore-doctors-scraper
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

3. Install Playwright browsers:
```bash
playwright install chromium
```

## Usage

### Basic Scraping

Run the main scraper:

```bash
python practo_scraper/perfect_scraper.py
```

The scraper will:
1. Navigate through medical specialties
2. Extract doctor profiles
3. Parse location information
4. Save data to CSV file in the `data/` folder

### Configuration

Edit `config.py` to customize:

- **Target specialties**: Add or remove medical specialties
- **Request delays**: Adjust rate limiting
- **Output format**: Change CSV filename or structure
- **Browser settings**: Modify Playwright configuration

```python
# Example config.py modifications
REQUEST_DELAY = 3  # Seconds between requests
MAX_DOCTORS_PER_SPECIALITY = 100  # Limit per specialty
OUTPUT_DIR = 'data'  # Output directory
```

## Project Structure

```
bangalore-doctors-scraper/
├── README.md                           # This file
├── requirements.txt                    # Python dependencies
├── config.py                          # Configuration settings
├── practo_scraper/
│   ├── perfect_scraper.py            # Main scraper implementation
│   ├── scrapy.cfg                    # Scrapy configuration
│   └── practo_scraper/
│       ├── __init__.py
│       ├── items.py                  # Data structure definitions
│       ├── middlewares.py            # Custom middlewares
│       ├── pipelines.py              # Data processing pipelines
│       ├── settings.py               # Scrapy settings
│       └── spiders/
│           ├── __init__.py
│           ├── bangalore_doctors.py  # Scrapy spider
│           └── comprehensive_bangalore_doctors.py
└── data/                             # Output directory
    └── bangalore_doctors_final.csv  # Generated dataset
```

## Ethical Scraping Practices

This project follows web scraping best practices:

### 1. Robots.txt Compliance
- Checks and respects robots.txt rules
- Avoids disallowed URLs
- Uses only permitted navigation paths

### 2. Rate Limiting
- Minimum 3-second delays between requests
- Single concurrent request per domain
- Randomized delays to appear more natural

### 3. Server-Friendly
- Proper User-Agent identification
- Graceful error handling
- No aggressive retry attempts
- Respects server load

### 4. Data Usage
- Educational and research purposes
- Proper attribution to data source
- No commercial use without permission

## Navigation Flow

```
Start: https://www.practo.com/bangalore
    ↓
Discover specialty pages
(e.g., /bangalore/cardiologist-doctors)
    ↓
Navigate through paginated listings
    ↓
Extract individual doctor profiles
    ↓
Parse multiple practice locations
    ↓
Save to structured CSV format
```

## Key Features Explained

### Multi-Location Handling

Many doctors practice at multiple clinics. The scraper:
- Detects multiple locations per doctor
- Creates separate entries for each location
- Maintains location_index for tracking
- Preserves all geographic data

### Location Extraction

Intelligent Bangalore area detection:
- Parses addresses and map links
- Extracts specific localities (Koramangala, Whitefield, etc.)
- Covers 100+ Bangalore neighborhoods
- Falls back to coordinate-based location when needed

### Error Recovery

Robust error handling includes:
- Automatic retry for failed requests
- Skip and continue on individual failures
- Checkpoint saving during long runs
- Detailed logging for debugging

## Use Cases

This dataset and scraper are valuable for:

1. **Healthcare Analytics**
   - Consultation fee patterns
   - Specialty distribution
   - Geographic healthcare gaps

2. **Machine Learning**
   - Fee prediction models
   - Rating prediction
   - Recommendation systems

3. **Chatbot Development**
   - Medical assistant chatbots
   - Doctor recommendation systems
   - Healthcare information services
   - **Real-world example**: [Medibot Project](https://github.com/PurpleRadish42/medibot)

4. **Market Research**
   - Healthcare pricing trends
   - Competitive analysis
   - Service availability mapping

5. **Academic Research**
   - Healthcare accessibility studies
   - Economic analysis
   - Geographic information systems

## Sample Analyses

The dataset enables various analyses:

- Average consultation fees by specialty
- Geographic distribution of healthcare services
- Experience vs. fee correlation
- Rating patterns across specialties
- Multi-location practice trends

## Dataset Link

The generated dataset is available on Kaggle:
[Bangalore Doctors Dataset](https://www.kaggle.com/datasets/kevinmathewsgeorge/bangalore-doctors-dataset-from-practo)

## Related Projects

This scraper and dataset have been used in:

- **[Medibot](https://github.com/PurpleRadish42/medibot)**: A medical chatbot that uses this dataset to help users find doctors in Bangalore based on specialty, location, and consultation fees.

## Limitations

- Data current as of scraping date
- Some profiles may have incomplete information
- Dependent on Practo.com data accuracy
- Bangalore-specific (not other cities)
- Requires periodic updates for freshness

## Future Enhancements

Potential improvements:

- [ ] Multi-city support
- [ ] Automated scheduling for periodic scraping
- [ ] Database storage instead of CSV
- [ ] Real-time data updates
- [ ] API endpoint for data access
- [ ] Advanced filtering options
- [ ] Email notifications for new doctors

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Data source: Practo.com
- Built with: Playwright, Scrapy, Python
- Inspired by: Need for healthcare transparency and accessibility
- Used in: [Medibot Project](https://github.com/PurpleRadish42/medibot) - A medical chatbot for doctor recommendations

## Contact

For questions, issues, or collaboration:

- GitHub: [@KevinG45](https://github.com/KevinG45)
- Email: kmgs452003@gmail.com
- Kaggle: [@kevinmathewsgeorge](https://www.kaggle.com/kevinmathewsgeorge)

## Disclaimer

This scraper is provided for educational and research purposes only. Users must:
- Comply with Practo.com's terms of service
- Respect robots.txt guidelines
- Use data responsibly and ethically
- Not use for commercial purposes without permission
- Provide proper attribution

The authors are not responsible for misuse of this tool or data.

---

**Star this repository if you find it useful!**
