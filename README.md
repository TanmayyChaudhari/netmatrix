# NetMatrix IP Tools

A lightweight, browser-based toolkit for common IPv4 network planning tasks like subnetting, VLSM, CIDR selection, overlap detection, and IP validation.

## Features

- Subnet calculator
- VLSM planner
- CIDR suggestion helper
- Subnet overlap checker
- IP address and network validation
- Fast, no-build setup (just open in browser)

## Demo / Run Locally

No installation required.

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/netmatrix-ip-tools.git
   ```
2. Go to the project folder:
   ```bash
   cd netmatrix-ip-tools
   ```
3. Open `index.html` in your browser.

## Project Structure

- `index.html` - Main UI layout
- `style.css` - Styling and responsive layout
- `script.js` - Main app wiring
- `ui.js` - UI interaction logic
- `validation.js` - Input validation utilities
- `subnetEngine.js` - Subnet calculation logic
- `vlsmEngine.js` - VLSM calculation logic
- `overlapEngine.js` - Network overlap detection
- `ipCheckerEngine.js` - IP/network checks
- `cidrSuggestionEngine.js` - CIDR suggestion logic

## Use Cases

- Planning subnet allocations for labs or internal networks
- Verifying if two networks overlap before deployment
- Checking whether entered IP/CIDR values are valid
- Practicing subnetting and VLSM concepts

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript (ES6)

## Roadmap

- Add export options (CSV/JSON)
- Add automated tests for all calculation engines
- Improve edge-case validation coverage
- Add IPv6-focused tools

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request

## License

This project is licensed under the MIT License.
