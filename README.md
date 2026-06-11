# NEXUS CAPITAL — Kenya Markets

![Nexus Capital](https://img.shields.io/badge/NSE-Dashboard-00C896?style=flat-square)
![Status](https://img.shields.io/badge/status-active-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

**Nexus Capital** is a sophisticated financial dashboard for the Nairobi Securities Exchange (NSE), providing real-time market intelligence, stock analysis, and investment tracking tools for Kenya Markets.

## 🎯 Features

### 📊 Market Intelligence
- **Real-time Stock Tickers** – Continuously scrolling ticker tape with live price updates
- **NASI Index Charts** – Interactive line chart tracking NSE All-Share Index (2026 YTD: +17.8%)
- **Market Heatmap** – Visual representation of top movers with color-coded performance (green = gainers, red = losers)
- **KPI Metrics** – Key performance indicators including market cap, trading volume, and gainers/losers

### 💼 Stock Analysis
- **NSE Top Movers Table** – Sortable list of stocks with real-time prices, changes, and trading volumes
- **Sector Performance Breakdown** – Visual bars showing performance across Banking, Telecom, Energy, Consumer, and Insurance sectors
- **Sector-based Filtering** – Quick filters for Banks, Telecom, and Energy stocks
- **Company Profiles** – P/E ratios, dividend yields, and sector classifications

### 📈 Portfolio & Watchlist
- **Custom Watchlist** – Track your favorite stocks (Safaricom, Equity, KCB, KenGen, Kenya Pipeline)
- **Price Alerts** – Real-time percentage change indicators
- **Portfolio Manager** – Add and manage your investment positions

### 📰 Market News & Macro
- **Live News Feed** – Market Intelligence covering CBK announcements, NSE bulletins, and economic data
- **Macroeconomic Dashboard** – CBK interest rates, inflation data, forex rates, and oil prices
- **Event Alerts** – Breaking news alerts (e.g., CBK MPC meetings)

### 🔍 Search & Navigation
- **Global Search** – Search stocks by symbol or company name with instant results
- **Responsive Sidebar Navigation** – Easy access to Markets, Tools, and Data sections
- **Mobile-Responsive Design** – Full functionality on desktop and mobile devices

## 📋 Market Data (June 2026)

### Top Stocks
| Symbol | Company | Price (KES) | Change | % Change | Sector |
|--------|---------|-------------|--------|----------|--------|
| SCOM | Safaricom Plc | 31.80 | +0.55 | +1.76% | Telecom |
| EQTY | Equity Group Holdings | 68.25 | +0.75 | +1.11% | Banking |
| KPC | Kenya Pipeline Co. | 19.50 | +1.20 | +6.56% | Energy |
| KNRE | Kenya Re-Insurance | 3.28 | +0.13 | +4.13% | Insurance |

### Key Metrics
- **NASI Index**: 205.87 (+17.8% YTD)
- **Market Cap**: KES 3.52 Trillion
- **CBK Rate**: 8.75%
- **May Inflation**: 6.7% (↑ from 4.4% in March)
- **USD/KES**: 128.40

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies – single HTML file deployment

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/gabrielkimutai001-design/nexus-capital.git
   cd nexus-capital
   ```

2. **Open Locally**
   ```bash
   # Simply open the file in your browser
   open index.html
   # Or on Linux
   firefox index.html
   ```

3. **Deploy to GitHub Pages**
   - Go to repository Settings → Pages
   - Select `main` branch as source
   - Your dashboard will be live at: `https://gabrielkimutai001-design.github.io/nexus-capital/`

## 🛠 Technology Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Charts**: Chart.js 4.4.0
- **Fonts**: DM Sans (UI), Space Mono (Data)
- **Design System**: Custom CSS variables for theming
- **Performance**: Optimized for fast load times and smooth animations

## 🎨 Design Features

### Dark Theme
- Professional dark background (#060C14)
- High contrast colors for accessibility
- Green accent (#00C896) for positive indicators
- Red accent (#FF4D6D) for negative indicators

### Interactive Elements
- Hover effects on stocks and news items
- Animated ticker tape with pause on hover
- Smooth transitions and staggered fade-in animations
- Responsive grid layouts

### Accessibility
- Semantic HTML structure
- Color-coded positive/negative values
- Readable font sizes and spacing
- Mobile-friendly sidebar navigation

## 📱 Responsive Design

- **Desktop** (1200px+): Full sidebar + content grid
- **Tablet** (900px - 1199px): 2-column grid layout
- **Mobile** (< 900px): Collapsible sidebar with hamburger menu

## 🔄 Real-time Updates

### Clock & Market Status
- Live EAT timezone clock
- NSE market open/close status indicator
- Automatic date formatting

### Data Simulation
Current implementation includes simulated June 2026 data. For production use, integrate with:
- NSE API for real-time stock data
- CBK API for macroeconomic indicators
- News APIs for market intelligence

## 📊 API Integration Ready

### Recommended Integrations
```javascript
// Example structure for API integration
async function updateStockData() {
  const response = await fetch('https://api.nse.co.ke/stocks');
  const data = await response.json();
  // Update UI with real data
}
```

## 🎯 Usage Guide

### Search Stocks
1. Click the search bar or use the search icon
2. Type stock symbol (e.g., "SCOM") or company name
3. Select from dropdown results

### Filter by Sector
1. Navigate to "NSE Top Movers" card
2. Click sector tabs (All, Banks, Telecom, Energy)
3. Table updates instantly

### Add to Watchlist
- Watchlist section on bottom-right shows tracked stocks
- Edit button allows customization

### View Market News
- Scroll to "Market Intelligence" section
- News items are tagged by category (Breaking, NSE, Macro, Bonds, Earnings)
- Click for more details

## 🔐 Security

- No user data collection
- No external API calls in current version
- Safe for educational and prototype purposes
- Ready for backend integration with authentication

## 📈 Future Roadmap

- [ ] Real NSE API integration
- [ ] User authentication & accounts
- [ ] Portfolio tracking & analytics
- [ ] Push notifications for alerts
- [ ] Advanced charting (candlestick, moving averages)
- [ ] Sentiment analysis
- [ ] Mobile app (React Native)
- [ ] Dark/Light theme toggle

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💼 Author

**Gabriel Kimutai**
- GitHub: [@gabrielkimutai001-design](https://github.com/gabrielkimutai001-design)
- Email: gabrielkimutai001@gmail.com

## 📞 Support & Feedback

For issues, suggestions, or questions:
- Open a GitHub Issue
- Check existing issues for similar topics
- Provide detailed reproduction steps for bugs

## 🙏 Acknowledgments

- **Nairobi Securities Exchange (NSE)** – Market data source
- **Central Bank of Kenya (CBK)** – Macroeconomic data
- **Chart.js** – Interactive charting library
- **Google Fonts** – Typography

---

**Last Updated**: June 11, 2026  
**Status**: Active Development  
**Version**: 1.0.0

> Building Kenya's financial market intelligence platform, one dashboard at a time.
