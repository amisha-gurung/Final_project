# 🏔️ Nepal Travel Path Finder

A sophisticated route optimization system for discovering the best travel paths through Nepal's beautiful districts, with intelligent place recommendations based on your interests.

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Data Sources](#data-sources)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

The Nepal Travel Path Finder is an intelligent travel planning application that helps users discover optimal routes between different districts in Nepal. Using advanced pathfinding algorithms and machine learning-based recommendations, the system suggests personalized travel itineraries based on user preferences and interests.

## ✨ Features

### Core Functionality
- **Smart Route Planning**: Find optimal paths between any two districts using A* algorithm
- **Multiple Route Options**: Compare top 3 alternative routes with distance calculations
- **Intelligent Recommendations**: Get personalized place suggestions based on your interests
- **Interactive Maps**: Visualize routes and recommended places on interactive Folium maps
- **Tag-based Filtering**: Filter destinations by interests (heritage, adventure, wildlife, etc.)

### Advanced Features
- **Real-time Distance Calculation**: Uses OSRM API for accurate route distances
- **Detour Planning**: Calculate optimal detours to visit recommended places
- **Best Route Selection**: AI-powered selection of the most suitable route
- **Individual Place Maps**: Detailed maps for each recommended destination

## 🔧 Prerequisites

- Python 3.8 or higher
- PyCharm IDE (recommended) or any Python IDE
- Internet connection (for map services and routing APIs)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/amisha-gurung/nepal-travel-path-finder.git
   cd "Route Optimization"
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python -m venv .venv
   # On Windows:
   .venv\Scripts\activate
   # On macOS/Linux:
   source .venv/bin/activate
   ```

3. **Install required dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## 🎮 Usage

1. **Start the application**
   ```bash
   streamlit run test2.py
   ```

2. **Open your web browser**
   - The application will automatically open at `http://localhost:8501`

3. **Plan your journey**
   - Select your **starting city** from the dropdown
   - Choose your **destination city**
   - Select your **interests/tags** (heritage, adventure, wildlife, etc.)
   - Click **"Find Best Travel Paths"**

4. **Explore results**
   - **All Routes Tab**: View top 3 route options with distances
   - **Route Places Tabs**: See recommended places for each route
   - **Best Route Tab**: View the AI-recommended optimal route
   - Click on recommended places to see detailed detour maps

## 📁 Project Structure

```
nepal-travel-path-finder/
├── README.md                           # Project documentation
├── LICENSE                             # MIT License
├── .gitignore                          # Git ignore rules
├── requirements.txt                    # Python dependencies
├── instruction.txt                     # Setup instructions
├── correctedData.csv                   # Tourism places dataset
├── test2.py                           # Main Streamlit application
├── recommendation.ipynb               # Recommendation system notebook
├── TagANdDistrictPreprocess.ipynb     # Data preprocessing notebook
└── .idea/                             # PyCharm configuration files (ignored)
```

### Key Files Description

- **`test2.py`**: Main application file with Streamlit interface
- **`correctedData.csv`**: Comprehensive dataset of 234 tourism places across Nepal
- **`recommendation.ipynb`**: Jupyter notebook for developing recommendation algorithms
- **`TagANdDistrictPreprocess.ipynb`**: Data preprocessing and analysis notebook

## 🛠️ Technologies Used

### Backend & Core
- **Python 3.12**: Primary programming language
- **Streamlit**: Web application framework
- **Pandas & NumPy**: Data manipulation and analysis
- **OSRM API**: Real-time routing and distance calculations

### Mapping & Visualization
- **Folium**: Interactive map generation
- **OSMnx**: OpenStreetMap integration
- **GeoPandas**: Geographic data processing
- **Shapely**: Geometric operations

### Additional Libraries
- **Requests**: API communications
- **Geopy**: Geographic calculations
- **NLTK**: Natural language processing for tags

## 📊 Data Sources

The application uses a curated dataset of **234 tourism places** across Nepal, including:

- **Geographic Information**: Latitude, longitude coordinates
- **Interest Categories**: Culture, adventure, wildlife, sightseeing, history scores
- **Descriptive Tags**: Heritage, temple, trekking, wildlife, etc.
- **Administrative Data**: District, province, headquarters information
- **Distance Metrics**: Calculated distances between places and district centers

### Supported Districts (24 total)
Kathmandu, Kaski, Bhaktapur, Lamjung, Tanahu, Myagdi, Chitwan, Lalitpur, Dolakha, Gorkha, Baglung, Parbat, Dhading, Makwanpur, Nawalpur, Manang, Mustang, Nuwakot, Kavrepalanchowk, Ramechhap, Rasuwa, Sindhupalchowk, Sindhuli, Syangja

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Setup

1. Install development dependencies:
   ```bash
   pip install jupyter matplotlib seaborn
   ```

2. Run tests before submitting:
   ```bash
   python -m pytest  # If tests are added
   ```

## 📝 Development Notes

- The application uses **A* pathfinding algorithm** for optimal route calculation
- **OSRM (Open Source Routing Machine)** provides real-time routing data
- Recommendation system uses **weighted scoring** based on user-selected tags
- Maps are generated using **Folium** with custom markers and styling

## 🐛 Troubleshooting

### Common Issues
1. **Import Errors**: Ensure all dependencies are installed via `pip install -r requirements.txt`
2. **Map Not Loading**: Check internet connection for map tiles and routing APIs
3. **Streamlit Issues**: Try running `streamlit --version` to verify installation
4. **Permission Errors**: Run terminal/command prompt as administrator if needed

### Performance Tips
- The application may take a few seconds to load routes with many waypoints
- Large datasets might require more memory; close unnecessary applications if needed
- Use a stable internet connection for optimal OSRM API performance

### Getting Help
- Check the [Issues](https://github.com/amisha-gurung/nepal-travel-path-finder/issues) page for known problems
- Create a new issue if you encounter bugs or have feature requests

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

### Third-party Services
- This project uses the OSRM API for routing calculations
- Map tiles are provided by OpenStreetMap contributors
- Please respect the terms of use for external APIs and data sources

## 🎯 Future Enhancements

- [ ] Add support for more districts in Nepal
- [ ] Implement user accounts and saved itineraries
- [ ] Add weather information integration
- [ ] Mobile-responsive design improvements
- [ ] Offline map support
- [ ] Multi-language support (Nepali, English)

## 👥 Authors

- **Amisha Gurung** - [amisha-gurung](https://github.com/amisha-gurung)
- **Aayusha Adhikari** - [aayusha-tech](https://github.com/aayusha-tech)

## 🙏 Acknowledgments

- Nepal Tourism Board for inspiration
- OpenStreetMap contributors for map data
- OSRM project for routing services
- Streamlit team for the amazing framework

---

**Happy Traveling! 🎒🏔️**

*Discover the beauty of Nepal through intelligent route planning.*

---

⭐ **Star this repository if you found it helpful!**