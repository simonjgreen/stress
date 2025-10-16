# Stress Test Web App

A modern, client-side web application for stress assessment based on two validated psychological instruments: the Dartmouth EAP Life Changes Stress Test and the Holmes-Rahe Stress Inventory.

## 🌐 Live Demo
Visit the live application at: [stress.sjg.io](https://stress.sjg.io)

## 📋 About

This web application provides users with two different stress assessment tools to help them understand their current stress levels and get personalized recommendations for stress management.

### Stress Tests Included

1. **Dartmouth EAP Life Changes Stress Test**
   - 43 life events with stress point values
   - Covers personal, work, family, and social changes
   - Scoring: 0-100 (Low), 101-200 (Moderate), 201-300 (High), 300+ (Very High)

2. **Holmes-Rahe Stress Inventory**
   - 43 life events with Life Change Units (LCU)
   - Research-based stress assessment tool
   - Scoring: 0-150 (Low), 151-300 (Moderate), 300+ (High)

## 🚀 Features

- **Pure Client-Side**: No server required, works entirely in the browser
- **Two Assessment Tools**: Choose between Dartmouth EAP or Holmes-Rahe stress tests
- **Real-Time Scoring**: Instant results with detailed interpretation
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Results Persistence**: Your results are saved locally for future reference
- **Printable Results**: Generate a printable report of your stress assessment
- **Modern UI**: Clean, accessible interface built with Tailwind CSS

## 🛠️ Technology Stack

- **Framework**: [Astro](https://astro.build/) - Static site generator
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- **Deployment**: [Cloudflare Workers](https://workers.cloudflare.com/) - Edge computing platform
- **Type**: Pure static site with client-side JavaScript

## 🏃‍♂️ Getting Started

### Prerequisites
- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd stress-test-app
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and visit `http://localhost:4321`

### Building for Production

```bash
npm run build
```

The built files will be in the `dist/` directory, ready for deployment to Cloudflare Workers.

## 📁 Project Structure

```
stress-test-app/
├── src/
│   ├── pages/
│   │   ├── index.astro          # Home page
│   │   ├── test.astro           # Questionnaire page
│   │   └── results.astro        # Results page
│   ├── components/
│   │   ├── Layout.astro         # Main layout component
│   │   ├── QuestionCard.astro   # Individual question component
│   │   ├── ProgressBar.astro    # Progress indicator
│   │   └── ResultsCard.astro    # Results display component
│   ├── data/
│   │   ├── dartmouth-questions.js    # Dartmouth EAP questions
│   │   └── holmes-rahe-questions.js  # Holmes-Rahe questions
│   └── styles/
│       └── global.css           # Global styles
├── public/                      # Static assets
├── astro.config.mjs            # Astro configuration
└── package.json
```

## 🧪 How It Works

1. **Choose Your Test**: Select between Dartmouth EAP or Holmes-Rahe stress assessment
2. **Answer Questions**: Go through 43 life events, indicating which have occurred in the past year
3. **Get Your Score**: Receive an instant calculation of your stress level
4. **View Results**: See detailed interpretation and personalized recommendations
5. **Save Results**: Your assessment is automatically saved locally for future reference

## 📊 Scoring System

### Dartmouth EAP Life Changes Stress Test
- **Low Stress (0-100 points)**: Minimal risk of stress-related health problems
- **Moderate Stress (101-200 points)**: 50% chance of developing stress-related health problems
- **High Stress (201-300 points)**: 80% chance of developing stress-related health problems
- **Very High Stress (300+ points)**: Very high risk of stress-related health problems

### Holmes-Rahe Stress Inventory
- **Low Stress (0-150 LCU)**: Low risk of stress-related illness
- **Moderate Stress (151-300 LCU)**: Moderate risk of stress-related illness
- **High Stress (300+ LCU)**: High risk of stress-related illness

## 🚀 Deployment

This application is designed to be deployed on Cloudflare Workers. The static build can be served from any static hosting service.

### Cloudflare Workers Deployment

1. Build the project: `npm run build`
2. Upload the `dist/` folder contents to Cloudflare Workers
3. Configure the domain to point to `stress.sjg.io`

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## ⚠️ Disclaimer

This application is for educational and informational purposes only. It is not a substitute for professional medical advice, diagnosis, or treatment. Always seek the advice of qualified health providers with questions you may have regarding a medical condition.

## 📚 References

- [Dartmouth EAP Life Changes Stress Test](https://www.dartmouth.edu/eap/library/lifechangestresstest.pdf)
- [Holmes-Rahe Stress Inventory](https://www.stress.org/wp-content/uploads/2024/02/Holmes-Rahe-Stress-inventory.pdf)
- [Astro Documentation](https://docs.astro.build/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)