<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eklavya - Decentralized Waste-to-Energy Dashboard</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --bg-primary: #080b11;
            --bg-secondary: #0f1522;
            --bg-card: #161e2e;
            --accent-green: #10b981;
            --accent-green-glow: rgba(16, 185, 129, 0.3);
            --accent-cyan: #06b6d4;
            --accent-orange: #f59e0b;
            --accent-purple: #8b5cf6;
            --text-main: #f3f4f6;
            --text-muted: #9ca3af;
            --border-color: #232f45;
            --font-main: 'Inter', sans-serif;
            --font-code: 'JetBrains Mono', monospace;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background-color: var(--bg-primary);
            color: var(--text-main);
            font-family: var(--font-main);
            line-height: 1.6;
            overflow-x: hidden;
        }

        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: var(--bg-primary);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--border-color);
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: var(--accent-green);
        }

        /* Enhanced Navigation Header */
        header {
            position: sticky;
            top: 0;
            z-index: 100;
            background: rgba(8, 11, 17, 0.9);
            backdrop-filter: blur(16px);
            border-bottom: 1px solid var(--border-color);
            padding: 0.85rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo-container {
            display: flex;
            align-items: center;
            gap: 0.85rem;
            cursor: pointer;
            text-decoration: none;
        }

        .logo-icon-badge {
            width: 44px;
            height: 44px;
            background: linear-gradient(135deg, rgba(16, 185, 129, 0.2), rgba(6, 182, 212, 0.2));
            border: 1px solid var(--accent-green);
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 0 15px var(--accent-green-glow);
            transition: all 0.3s ease;
        }

        .logo-container:hover .logo-icon-badge {
            transform: rotate(10deg) scale(1.05);
            box-shadow: 0 0 25px var(--accent-green-glow);
        }

        .logo-icon-badge i {
            font-size: 1.3rem;
            background: linear-gradient(135deg, var(--accent-green), var(--accent-cyan));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .logo-text-group {
            display: flex;
            flex-direction: column;
        }

        .logo-title {
            font-size: 1.45rem;
            font-weight: 800;
            letter-spacing: 1px;
            background: linear-gradient(135deg, #ffffff 30%, var(--accent-cyan) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            line-height: 1.1;
        }

        .logo-subtitle {
            font-size: 0.68rem;
            color: var(--accent-green);
            letter-spacing: 1.5px;
            text-transform: uppercase;
            font-weight: 600;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-muted);
            text-decoration: none;
            font-weight: 500;
            font-size: 0.95rem;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--accent-green);
        }

        .status-badge {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            background: rgba(16, 185, 129, 0.1);
            border: 1px solid var(--accent-green);
            padding: 0.4rem 0.85rem;
            border-radius: 20px;
            font-size: 0.82rem;
            color: var(--accent-green);
            font-weight: 600;
        }

        .pulse-dot {
            width: 8px;
            height: 8px;
            background-color: var(--accent-green);
            border-radius: 50%;
            box-shadow: 0 0 8px var(--accent-green);
            animation: pulse 1.5s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(0.95); opacity: 0.8; }
            50% { transform: scale(1.25); opacity: 1; }
            100% { transform: scale(0.95); opacity: 0.8; }
        }

        .hero {
            padding: 3.5rem 2rem 2.5rem;
            max-width: 1200px;
            margin: 0 auto;
            text-align: center;
        }

        .hero h1 {
            font-size: 2.8rem;
            font-weight: 800;
            margin-bottom: 0.8rem;
            background: linear-gradient(135deg, #ffffff 0%, #9ca3af 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero p {
            font-size: 1.15rem;
            color: var(--text-muted);
            max-width: 850px;
            margin: 0 auto;
        }

        .container {
            max-width: 1350px;
            margin: 0 auto;
            padding: 0 2rem 4rem;
            display: flex;
            flex-direction: column;
            gap: 2.5rem;
        }

        .card {
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: 16px;
            padding: 2rem;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
        }

        .section-title {
            font-size: 1.4rem;
            font-weight: 700;
            margin-bottom: 1.5rem;
            display: flex;
            align-items: center;
            gap: 0.75rem;
            color: #fff;
        }

        .section-title i {
            color: var(--accent-cyan);
        }

        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
        }

        .grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }

        .simulator-box {
            background: var(--bg-card);
            border-radius: 12px;
            padding: 1.5rem;
            border: 1px solid var(--border-color);
        }

        .control-group {
            margin-bottom: 1.25rem;
        }

        .control-group label {
            display: flex;
            justify-content: space-between;
            font-weight: 600;
            margin-bottom: 0.5rem;
            font-size: 0.92rem;
        }

        .text-input {
            width: 100%;
            padding: 0.8rem 1rem;
            background: var(--bg-primary);
            border: 1px solid var(--border-color);
            color: var(--accent-green);
            border-radius: 8px;
            font-family: var(--font-code);
            font-size: 1.05rem;
            font-weight: 600;
            outline: none;
        }

        .text-input:focus {
            border-color: var(--accent-green);
            box-shadow: 0 0 8px var(--accent-green-glow);
        }

        .select-input {
            width: 100%;
            padding: 0.8rem;
            background: var(--bg-primary);
            border: 1px solid var(--border-color);
            color: var(--text-main);
            border-radius: 8px;
            font-family: var(--font-main);
            font-size: 0.9rem;
            outline: none;
        }

        .select-input optgroup {
            background: var(--bg-secondary);
            color: var(--accent-cyan);
            font-weight: 700;
        }

        .select-input option {
            background: var(--bg-primary);
            color: var(--text-main);
        }

        .metric-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 1.25rem;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .metric-card .title {
            font-size: 0.8rem;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .metric-card .value {
            font-size: 1.8rem;
            font-weight: 800;
            color: var(--accent-green);
            margin: 0.4rem 0;
            font-family: var(--font-code);
        }

        .metric-card .subtitle {
            font-size: 0.78rem;
            color: var(--text-muted);
        }

        .location-item {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 1.25rem;
            transition: all 0.25s ease;
        }

        .location-item:hover {
            border-color: var(--accent-green);
            transform: translateY(-2px);
        }

        .location-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 0.5rem;
        }

        .location-name {
            font-weight: 700;
            font-size: 1.05rem;
            color: #fff;
        }

        .location-type {
            font-size: 0.72rem;
            background: rgba(6, 182, 212, 0.15);
            color: var(--accent-cyan);
            padding: 0.2rem 0.6rem;
            border-radius: 10px;
            border: 1px solid var(--accent-cyan);
        }

        .progress-bar-container {
            background: var(--bg-primary);
            border-radius: 6px;
            height: 8px;
            width: 100%;
            margin-top: 0.75rem;
            overflow: hidden;
        }

        .progress-bar {
            height: 100%;
            background: linear-gradient(90deg, var(--accent-green), var(--accent-cyan));
            border-radius: 6px;
            width: 0%;
            transition: width 0.5s ease;
        }

        /* AI Chatbot Layout */
        .ai-chat-container {
            display: flex;
            flex-direction: column;
            height: 560px;
            background: var(--bg-card);
            border-radius: 12px;
            border: 1px solid var(--border-color);
            overflow: hidden;
        }

        .ai-chat-header {
            background: var(--bg-primary);
            padding: 1rem 1.5rem;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .ai-chat-header-info {
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .ai-avatar {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, var(--accent-green), var(--accent-cyan));
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #000;
            font-size: 1.1rem;
            box-shadow: 0 0 12px var(--accent-green-glow);
        }

        .ai-chat-messages {
            flex: 1;
            padding: 1.5rem;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 1.25rem;
        }

        .chat-message {
            max-width: 85%;
            padding: 0.95rem 1.25rem;
            border-radius: 12px;
            font-size: 0.93rem;
            line-height: 1.6;
            animation: fadeIn 0.25s ease-in-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .chat-message.bot {
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            color: var(--text-main);
            align-self: flex-start;
            border-top-left-radius: 2px;
        }

        .chat-message.user {
            background: var(--accent-green);
            color: #04120a;
            font-weight: 600;
            align-self: flex-end;
            border-top-right-radius: 2px;
        }

        .chat-message ul {
            margin-left: 1.2rem;
            margin-top: 0.4rem;
        }

        .chat-message code {
            font-family: var(--font-code);
            background: rgba(0, 0, 0, 0.4);
            padding: 0.15rem 0.4rem;
            border-radius: 4px;
            color: var(--accent-cyan);
        }

        .typing-indicator {
            display: flex;
            gap: 5px;
            align-items: center;
            padding: 0.8rem 1.2rem;
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            align-self: flex-start;
            border-top-left-radius: 2px;
            width: fit-content;
        }

        .typing-dot {
            width: 7px;
            height: 7px;
            background: var(--accent-green);
            border-radius: 50%;
            animation: bounce 1.4s infinite ease-in-out both;
        }

        .typing-dot:nth-child(1) { animation-delay: -0.32s; }
        .typing-dot:nth-child(2) { animation-delay: -0.16s; }

        @keyframes bounce {
            0%, 80%, 100% { transform: scale(0); }
            40% { transform: scale(1); }
        }

        .quick-prompts {
            display: flex;
            gap: 0.5rem;
            padding: 0.6rem 1rem;
            background: var(--bg-primary);
            overflow-x: auto;
            border-top: 1px solid var(--border-color);
        }

        .quick-pill {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            color: var(--text-muted);
            padding: 0.35rem 0.75rem;
            border-radius: 15px;
            font-size: 0.76rem;
            white-space: nowrap;
            cursor: pointer;
            transition: all 0.2s;
        }

        .quick-pill:hover {
            color: var(--accent-green);
            border-color: var(--accent-green);
        }

        .ai-chat-input {
            padding: 1rem;
            background: var(--bg-primary);
            border-top: 1px solid var(--border-color);
            display: flex;
            gap: 0.75rem;
        }

        .ai-chat-input input {
            flex: 1;
            background: var(--bg-secondary);
            border: 1px solid var(--border-color);
            padding: 0.8rem 1rem;
            border-radius: 8px;
            color: #fff;
            outline: none;
            font-family: var(--font-main);
            font-size: 0.95rem;
        }

        .ai-chat-input input:focus {
            border-color: var(--accent-green);
        }

        .ai-chat-input button {
            background: var(--accent-green);
            color: #000;
            border: none;
            padding: 0 1.5rem;
            border-radius: 8px;
            font-weight: 700;
            cursor: pointer;
            transition: opacity 0.2s, transform 0.1s;
        }

        .ai-chat-input button:hover {
            opacity: 0.9;
            transform: scale(1.02);
        }

        .spec-box {
            border-left: 3px solid var(--accent-green);
            padding-left: 1rem;
            margin-bottom: 0.5rem;
        }

        .spec-box h4 {
            color: #fff;
            margin-bottom: 0.2rem;
            font-size: 0.98rem;
        }

        .spec-box p {
            color: var(--text-muted);
            font-size: 0.85rem;
        }

        @media (max-width: 900px) {
            .grid-2 { grid-template-columns: 1fr; }
            .hero h1 { font-size: 2.1rem; }
            .nav-links { display: none; }
        }
    </style>
</head>
<body>

    <header>
        <a href="#" class="logo-container">
            <div class="logo-icon-badge">
                <i class="fa-solid fa-bolt-lightning"></i>
            </div>
            <div class="logo-text-group">
                <span class="logo-title">EKLAVYA</span>
                <span class="logo-subtitle">Clean Energy Intelligence</span>
            </div>
        </a>
        <ul class="nav-links">
            <li><a href="#simulator">Simulator</a></li>
            <li><a href="#locations">Engine Grid</a></li>
            <li><a href="#specs">Technical Specs</a></li>
            <li><a href="#ai-assistant">Eklavya AI</a></li>
        </ul>
        <div class="status-badge">
            <div class="pulse-dot"></div>
            <span>8 Engines Active</span>
        </div>
    </header>

    <section class="hero">
        <h1>Decentralized Waste-to-Energy Network</h1>
        <p>Monitor, simulate, and optimize real-time organic waste anaerobic digestion and high-efficiency electrical output using Eklavya micro-converter units.</p>
    </section>

    <main class="container">

        <section class="card" id="simulator">
            <div class="section-title">
                <i class="fa-solid fa-sliders"></i>
                <span>Interactive Conversion Engine Simulator</span>
            </div>
            
            <div class="grid-2">
                <div class="simulator-box">
                    <div class="control-group">
                        <label for="wasteTextInput">
                            <span>Waste Feed Input Amount (kg)</span>
                            <span id="wasteValFormatted" style="color: var(--accent-green);">(25.00 Tons)</span>
                        </label>
                        <input type="number" id="wasteTextInput" class="text-input" value="25000" min="1" placeholder="Enter amount in kg..." oninput="updateMetrics()">
                    </div>

                    <div class="control-group">
                        <label for="wasteType">Feedstock / Organic Waste Type (100+ Categories)</label>
                        <select id="wasteType" class="select-input" onchange="updateMetrics()">
                            <optgroup label="--- Food Service, Kitchen & Hospitality Waste ---">
                                <option value="1.20" selected>1. Kitchen Food Scraps & Cooked Meals</option>
                                <option value="2.50">2. Restaurant Fats, Oils & Grease (FOG)</option>
                                <option value="1.15">3. Supermarket Produce & Fruit Refuse</option>
                                <option value="1.40">4. Bakery Dough, Yeast & Pastry Scrap</option>
                                <option value="1.60">5. Spoiled Dairy, Cheese & Whey Waste</option>
                                <option value="1.35">6. Hotel Buffet & Plate Waste</option>
                                <option value="1.25">7. Commercial Kitchen Vegetable Peels</option>
                                <option value="1.45">8. Fast Food Deep Fryer Waste Oil</option>
                                <option value="0.95">9. Expired Canned Food Organics</option>
                                <option value="1.30">10. Meat & Poultry Prep Trimmings</option>
                                <option value="1.10">11. Institutional Cafeteria Scrap</option>
                            </optgroup>

                            <optgroup label="--- Agricultural Crops, Straw & Field Residues ---">
                                <option value="1.30">12. Corn Stover & Maize Husks</option>
                                <option value="1.10">13. Sugarcane Bagasse & Field Residue</option>
                                <option value="1.00">14. Rice Straw & Paddy Husks</option>
                                <option value="0.95">15. Wheat Straw & Cereal Chaff</option>
                                <option value="0.85">16. Citrus Peel & Juice Press Residue</option>
                                <option value="1.35">17. Spent Coffee Grounds & Parchment</option>
                                <option value="1.20">18. Cassava Peels & Starch Scrap</option>
                                <option value="0.90">19. Cotton Stalks & Field Biomass</option>
                                <option value="0.80">20. Tea Processing Dust & Leaves</option>
                                <option value="1.05">21. Sorghum Residues & Stalks</option>
                                <option value="0.95">22. Barley & Rye Crop Straw</option>
                                <option value="1.15">23. Banana Pseudostems & Leaves</option>
                                <option value="0.85">24. Pineapple Peel & Stalk Pulp</option>
                                <option value="1.25">25. Cocoa Pod Husks & Beans</option>
                                <option value="1.10">26. Peanut Shells & Legume Biomass</option>
                                <option value="0.90">27. Sunflower Stalks & Seed Husks</option>
                                <option value="1.00">28. Canola Straw & Rapeseed Meal</option>
                                <option value="1.40">29. Coconut Shell Dust & Coir Pith</option>
                                <option value="0.80">30. Tobacco Field Stalk Residue</option>
                                <option value="0.95">31. Soybean Straw & Hull Residue</option>
                            </optgroup>

                            <optgroup label="--- Livestock, Animal Manure & Aquaculture ---">
                                <option value="0.75">32. Cattle Manure Slurry</option>
                                <option value="1.30">33. Poultry Litter & Chicken Manure</option>
                                <option value="0.85">34. Swine / Pig Manure Slurry</option>
                                <option value="0.70">35. Sheep & Goat Farm Manure</option>
                                <option value="0.80">36. Horse Stable Bedding & Manure</option>
                                <option value="2.20">37. Slaughterhouse Blood & Offal</option>
                                <option value="2.00">38. Fish Cannery Offal & Processing Scrap</option>
                                <option value="0.80">39. Dairy Barn Washings & Sludge</option>
                                <option value="1.10">40. Duck & Waterfowl Farm Litter</option>
                                <option value="0.75">41. Rabbit Farm Scrap & Manure</option>
                                <option value="1.80">42. Hatchery Shell & Egg Processing Scrap</option>
                                <option value="1.90">43. Shrimp & Shellfish Waste</option>
                            </optgroup>

                            <optgroup label="--- Industrial Food Processing & Beverage ---">
                                <option value="1.40">44. Brewery Spent Grain (BSG)</option>
                                <option value="1.10">45. Winery Grape Pomace & Skins</option>
                                <option value="1.30">46. Distillery Spent Wash & Mash</option>
                                <option value="1.80">47. Palm Oil Mill Effluent (POME)</option>
                                <option value="1.50">48. Olive Oil Mill Wastewater (OMW)</option>
                                <option value="1.25">49. Fruit Juice Extraction Sludge</option>
                                <option value="1.40">50. Potato Starch Processing Sludge</option>
                                <option value="1.60">51. Sugar Refinery Molasses Residue</option>
                                <option value="1.35">52. Vegetable Oil Refining Sludge</option>
                                <option value="1.15">53. Confectionery Scrap & Sugar Waste</option>
                                <option value="1.45">54. Tofu & Soy Milk Processing Waste</option>
                                <option value="1.30">55. Tomato Paste Processing Scrap</option>
                            </optgroup>

                            <optgroup label="--- Municipal & Urban Organic Waste ---">
                                <option value="0.90">56. Organic MSW (Sorted Food Waste)</option>
                                <option value="0.80">57. Municipal Grass & Yard Clippings</option>
                                <option value="0.75">58. Tree Leaves & Garden Prunings</option>
                                <option value="0.85">59. Sewage Sludge (Primary Treated)</option>
                                <option value="0.95">60. Sewage Sludge (Secondary Activated)</option>
                                <option value="1.00">61. Public Market Organic Refuse</option>
                                <option value="0.85">62. Park Landscape Green Biomass</option>
                                <option value="0.90">63. Municipal Street Tree Prunings</option>
                            </optgroup>

                            <optgroup label="--- Industrial & Bio-Chemical Byproducts ---">
                                <option value="2.80">64. Crude Glycerol (Biodiesel Byproduct)</option>
                                <option value="0.65">65. Paper Mill Pulp Sludge</option>
                                <option value="0.60">66. Textile Natural Fiber Sludge</option>
                                <option value="1.10">67. Pharmaceutical Fermentation Mash</option>
                                <option value="0.90">68. Tannery Organic Hide Scrap</option>
                                <option value="1.05">69. Bio-Ethanol Stillage Residue</option>
                                <option value="0.70">70. Cardboard & Pulp Hydropulper Sludge</option>
                                <option value="1.20">71. Chemical Bio-Scrubber Sludge</option>
                            </optgroup>

                            <optgroup label="--- Forestry, Wood & Plant Biomass ---">
                                <option value="0.70">72. Sawmill Fine Sawdust</option>
                                <option value="0.65">73. Softwood Bark & Timber Scrap</option>
                                <option value="0.80">74. Bamboo Processing Chips</option>
                                <option value="0.75">75. Hardwood Shavings & Dust</option>
                                <option value="0.85">76. Eucalyptus Forestry Residue</option>
                                <option value="0.80">77. Pine Needle Forest Floor Scrap</option>
                                <option value="0.90">78. Willow Short Rotation Coppice</option>
                            </optgroup>

                            <optgroup label="--- Aquatic, Marine & Algal Feedstocks ---">
                                <option value="1.10">79. Microalgae Cultured Biomass</option>
                                <option value="0.95">80. Macroalgae Seaweed Residue</option>
                                <option value="1.05">81. Invasive Water Hyacinth Biomass</option>
                                <option value="0.90">82. Duckweed (Lemna) Aquatic Biomass</option>
                                <option value="1.00">83. Coastal Drift Seaweed Harvest</option>
                                <option value="1.15">84. Spirulina Cultivation Scrap</option>
                            </optgroup>

                            <optgroup label="--- Energy Crops & Dedicated Biomass ---">
                                <option value="1.20">85. Miscanthus Giant Switchgrass</option>
                                <option value="1.15">86. Napier Grass (Elephant Grass)</option>
                                <option value="1.10">87. Energy Beet Pulp & Tops</option>
                                <option value="1.25">88. Forage Sorghum Silage</option>
                                <option value="1.15">89. Hybrid Pennisetum Grass</option>
                                <option value="1.05">90. Alfalfa Silage & Hay Residue</option>
                            </optgroup>

                            <optgroup label="--- Specialty Organic Wastes ---">
                                <option value="1.30">91. Spoiled Seed Grain & Corn</option>
                                <option value="1.40">92. Bakery Flour Dust & Sweepings</option>
                                <option value="1.10">93. Nursery Potting Soil Organics</option>
                                <option value="1.50">94. Rendered Animal Fat Residue</option>
                                <option value="1.20">95. Essential Oil Herb Residue</option>
                                <option value="1.35">96. Spice Mill Processing Dust</option>
                                <option value="1.25">97. Cocoa Butter Refining Scrap</option>
                                <option value="1.15">98. Tobacco Leaf Scrap Processing</option>
                                <option value="1.00">99. Biodegradable Food Packaging Scrap</option>
                                <option value="1.10">100. Commercial Floriculture Cut Waste</option>
                                <option value="1.25">101. Mushroom Cultivation Spent Substrate</option>
                                <option value="1.05">102. Botanical Extraction Residue</option>
                            </optgroup>
                        </select>
                    </div>

                    <div class="control-group">
                        <label for="efficiency">Digester Thermal Efficiency & Thermal Mode</label>
                        <select id="efficiency" class="select-input" onchange="updateMetrics()">
                            <option value="0.82">Psychrophilic Digestion Mode (15°C - Ambient Baseline)</option>
                            <option value="0.88">Low-Temp Mesophilic Mode (30°C - Standard Rural)</option>
                            <option value="0.92">Standard Mesophilic Mode (37°C - Industrial Norm)</option>
                            <option value="0.95">High-Performance Mesophilic Mode (42°C - Accelerated)</option>
                            <option value="0.97" selected>Thermophilic High-Yield Mode (55°C - Eklavya Standard)</option>
                            <option value="0.99">Hyper-Thermophilic Advanced Mode (65°C - Maximum Yield)</option>
                        </select>
                    </div>
                </div>

                <div class="grid-2">
                    <div class="metric-card">
                        <span class="title">Est. Power Generated</span>
                        <div class="value" id="powerOutput">12,125 kWh</div>
                        <span class="subtitle"><i class="fa-solid fa-bolt"></i> Delivered to local microgrid</span>
                    </div>

                    <div class="metric-card">
                        <span class="title">Biogas Yield (CH₄)</span>
                        <div class="value" id="gasYield">3,125 m³</div>
                        <span class="subtitle"><i class="fa-solid fa-fire-flame-simple"></i> Methane purity ~62%</span>
                    </div>

                    <div class="metric-card">
                        <span class="title">Homes Powered / Day</span>
                        <div class="value" id="homesPowered">404</div>
                        <span class="subtitle"><i class="fa-solid fa-house"></i> Avg household standard usage</span>
                    </div>

                    <div class="metric-card">
                        <span class="title">CO₂ Offset Equivalent</span>
                        <div class="value" id="co2Offset">17.8 Tons</div>
                        <span class="subtitle"><i class="fa-solid fa-leaf"></i> Greenhouse gas prevented</span>
                    </div>
                </div>
            </div>
        </section>

        <section class="card" id="locations">
            <div class="section-title">
                <i class="fa-solid fa-network-wired"></i>
                <span>Active Eklavya Converter Engine Facilities</span>
            </div>
            <p style="color: var(--text-muted); margin-bottom: 1.5rem;">Monitored live capacity, storage load, and active inverter state across nodes.</p>

            <div class="grid-3" id="locationGrid"></div>
        </section>

        <section class="card" id="specs">
            <div class="section-title">
                <i class="fa-solid fa-microchip"></i>
                <span>Eklavya Hardware & Software Architecture</span>
            </div>

            <div class="grid-3">
                <div class="spec-box">
                    <h4>Anaerobic Digestion Assembly</h4>
                    <p>Continuous stirred-tank reactor (CSTR) designed for rapid conversion of complex organic biomass into biogas utilizing thermophilic bacterial strains.</p>
                </div>
                <div class="spec-box">
                    <h4>Microcontroller Feed Control</h4>
                    <p>STM32/ESP32-driven telemetry loop running automated biomass pumps, adjusting retention time dynamically based on real-time load.</p>
                </div>
                <div class="spec-box">
                    <h4>Gas Composition Sensors</h4>
                    <p>Integrated optical infrared sensors tracking CH₄, CO₂, and H₂S levels to ensure high-yield combustion.</p>
                </div>
                <div class="spec-box">
                    <h4>Grid-Tied Inverter Module</h4>
                    <p>High-efficiency pure sine wave DC-AC inverter delivering 98.4% conversion efficiency directly into local distribution grids.</p>
                </div>
                <div class="spec-box">
                    <h4>Modular Steel Frame</h4>
                    <p>Weatherproof containerized frame constructed from reinforced structural steel for decentralized deployment.</p>
                </div>
                <div class="spec-box">
                    <h4>Byproduct Recovery System</h4>
                    <p>Extracts nutrient-dense liquid digestate and solid bio-fertilizer safely, creating a zero-waste closed loop.</p>
                </div>
            </div>
        </section>

        <section class="card" id="ai-assistant">
            <div class="section-title">
                <i class="fa-solid fa-robot"></i>
                <span>Eklavya AI Core - General & Technical Neural Intelligence</span>
            </div>

            <div class="ai-chat-container">
                <div class="ai-chat-header">
                    <div class="ai-chat-header-info">
                        <div class="ai-avatar"><i class="fa-solid fa-brain"></i></div>
                        <div>
                            <strong style="color: #fff; display: block; font-size: 0.95rem;">Eklavya Intelligent Assistant</strong>
                            <span style="color: var(--accent-green); font-size: 0.75rem;"><i class="fa-solid fa-circle" style="font-size: 8px;"></i> System Telemetry & Knowledge Engine Active</span>
                        </div>
                    </div>
                    <div style="font-size: 0.8rem; color: var(--text-muted); font-family: var(--font-code);">
                        EKLAVYA-OMNI-AI
                    </div>
                </div>

                <div class="ai-chat-messages" id="chatWindow">
                    <div class="chat-message bot">
                        Hello! I am <strong>Eklavya AI</strong>. You can ask me about renewable energy, waste-to-energy conversion, system math, physics, coding, general knowledge, or any other topic. How can I help you today?
                    </div>
                </div>

                <div class="quick-prompts">
                    <div class="quick-pill" onclick="sendQuickPrompt('What is our current live calculation in the simulator?')">📊 Current Simulator Telemetry</div>
                    <div class="quick-pill" onclick="sendQuickPrompt('Which feedstock yields the highest energy in the 100+ list?')">🔥 Top 5 Energy Feedstocks</div>
                    <div class="quick-pill" onclick="sendQuickPrompt('Calculate energy yield for 40000 kg of restaurant grease')">🧮 Custom 40 Ton Calculation</div>
                    <div class="quick-pill" onclick="sendQuickPrompt('Explain how anaerobic digestion works step by step')">⚙️ How Digestion Works</div>
                    <div class="quick-pill" onclick="sendQuickPrompt('What are the advantages of thermophilic over mesophilic digestion?')">🌡️ Thermophilic vs Mesophilic</div>
                </div>

                <div class="ai-chat-input">
                    <input type="text" id="userInput" placeholder="Ask any question about waste-to-energy, science, math, coding..." onkeydown="handleKey(event)">
                    <button onclick="sendMessage()"><i class="fa-solid fa-paper-plane"></i> Send</button>
                </div>
            </div>
        </section>

    </main>

    <script>
        const engineLocations = [
            { id: 1, name: "Alpha Hub - Metro South", type: "High-Capacity Urban", capacityKg: 150000, currentStorageKg: 112000, powerKW: 450 },
            { id: 2, name: "Beta Facility - Industrial Park", type: "Heavy Industrial", capacityKg: 250000, currentStorageKg: 198000, powerKW: 820 },
            { id: 3, name: "Gamma Unit - Agri-Valley", type: "Agricultural Biomass", capacityKg: 100000, currentStorageKg: 45000, powerKW: 290 },
            { id: 4, name: "Delta Hub - North Eco-Zone", type: "Municipal Clean Energy", capacityKg: 180000, currentStorageKg: 135000, powerKW: 510 },
            { id: 5, name: "Epsilon Station - Harbor Port", type: "Commercial Bulk", capacityKg: 300000, currentStorageKg: 270000, powerKW: 1100 },
            { id: 6, name: "Zeta Converter - Tech Campus", type: "Micro-Decentralized", capacityKg: 50000, currentStorageKg: 22000, powerKW: 120 },
            { id: 7, name: "Omega Unit - Bio-Refinery East", type: "Industrial Biosolids", capacityKg: 200000, currentStorageKg: 160000, powerKW: 680 },
            { id: 8, name: "Sigma Converter - Rural Grid North", type: "Agricultural Decentralized", capacityKg: 80000, currentStorageKg: 31000, powerKW: 190 }
        ];

        let currentSimulatorState = {
            wasteKg: 25000,
            wasteTypeName: "Kitchen Food Scraps & Cooked Meals",
            density: 1.2,
            efficiency: 0.97,
            kwh: 12125,
            biogasM3: 3125,
            homes: 404,
            co2Tons: 17.8
        };

        function renderLocations() {
            const container = document.getElementById("locationGrid");
            container.innerHTML = "";

            engineLocations.forEach(loc => {
                const percentage = Math.round((loc.currentStorageKg / loc.capacityKg) * 100);
                const card = document.createElement("div");
                card.className = "location-item";
                card.innerHTML = `
                    <div class="location-header">
                        <span class="location-name">${loc.name}</span>
                        <span class="location-type">${loc.type}</span>
                    </div>
                    <div style="font-size: 0.85rem; color: var(--text-muted); margin-top: 0.5rem;">
                        <div><i class="fa-solid fa-microchip"></i> Output: <strong>${loc.powerKW} kW</strong></div>
                        <div><i class="fa-solid fa-boxes-stacked"></i> Storage: <strong>${loc.currentStorageKg.toLocaleString()} / ${loc.capacityKg.toLocaleString()} kg</strong> (${percentage}%)</div>
                    </div>
                    <div class="progress-bar-container">
                        <div class="progress-bar" style="width: ${percentage}%;"></div>
                    </div>
                `;
                container.appendChild(card);
            });
        }

        function updateMetrics() {
            const wasteInputElem = document.getElementById("wasteTextInput");
            let wasteKg = parseFloat(wasteInputElem.value);

            if (isNaN(wasteKg) || wasteKg < 0) {
                wasteKg = 0;
            }

            const selectElem = document.getElementById("wasteType");
            const density = parseFloat(selectElem.value);
            const wasteTypeName = selectElem.options[selectElem.selectedIndex].text;
            const efficiency = parseFloat(document.getElementById("efficiency").value);

            document.getElementById("wasteValFormatted").innerText = "(" + (wasteKg / 1000).toFixed(2) + " Tons)";

            const m3Biogas = wasteKg * 0.125 * density;
            const kwhGenerated = m3Biogas * 2.1 * efficiency;
            const homes = Math.round(kwhGenerated / 30);
            const co2 = (kwhGenerated * 0.0007).toFixed(1);

            document.getElementById("powerOutput").innerText = Math.round(kwhGenerated).toLocaleString() + " kWh";
            document.getElementById("gasYield").innerText = Math.round(m3Biogas).toLocaleString() + " m³";
            document.getElementById("homesPowered").innerText = homes.toLocaleString();
            document.getElementById("co2Offset").innerText = co2 + " Tons";

            currentSimulatorState = {
                wasteKg: wasteKg,
                wasteTypeName: wasteTypeName,
                density: density,
                efficiency: efficiency,
                kwh: Math.round(kwhGenerated),
                biogasM3: Math.round(m3Biogas),
                homes: homes,
                co2Tons: co2
            };
        }

        function sendQuickPrompt(promptText) {
            document.getElementById("userInput").value = promptText;
            sendMessage();
        }

        function sendMessage() {
            const inputField = document.getElementById("userInput");
            const text = inputField.value.trim();
            if (!text) return;

            appendChat(text, "user");
            inputField.value = "";

            showTypingIndicator();

            const thinkTime = Math.floor(Math.random() * 400) + 400;

            setTimeout(() => {
                removeTypingIndicator();
                const reply = eklavyaOmniAi(text);
                appendChat(reply, "bot");
            }, thinkTime);
        }

        function handleKey(e) {
            if (e.key === "Enter") sendMessage();
        }

        function appendChat(msg, sender) {
            const chatWindow = document.getElementById("chatWindow");
            const div = document.createElement("div");
            div.className = `chat-message ${sender}`;
            div.innerHTML = msg;
            chatWindow.appendChild(div);
            chatWindow.scrollTop = chatWindow.scrollHeight;
        }

        function showTypingIndicator() {
            const chatWindow = document.getElementById("chatWindow");
            const div = document.createElement("div");
            div.className = "typing-indicator";
            div.id = "typingIndicator";
            div.innerHTML = `<div class="typing-dot"></div><div class="typing-dot"></div><div class="typing-dot"></div>`;
            chatWindow.appendChild(div);
            chatWindow.scrollTop = chatWindow.scrollHeight;
        }

        function removeTypingIndicator() {
            const indicator = document.getElementById("typingIndicator");
            if (indicator) indicator.remove();
        }

        /* Comprehensive AI Logic */
        function eklavyaOmniAi(userText) {
            const q = userText.toLowerCase().trim();

            // 1. Math evaluation for general queries like "calculate 12 * 45" or "what is 250 / 5"
            if (q.startsWith("what is ") || q.startsWith("calculate ") || q.startsWith("eval ")) {
                const mathExpr = q.replace(/what is|calculate|eval/g, "").replace(/[^0-9\+\-\*\/\.\(\)\s]/g, "").trim();
                if (mathExpr.length > 0 && /[0-9]/.test(mathExpr)) {
                    try {
                        const evalResult = Function(`'use strict'; return (${mathExpr})`)();
                        if (typeof evalResult === 'number' && !isNaN(evalResult)) {
                            return `<strong>🧮 Calculation Result:</strong><br><br><code>${mathExpr}</code> = <strong>${evalResult.toLocaleString()}</strong>`;
                        }
                    } catch (e) {
                        // fallback to standard response if math evaluation fails
                    }
                }
            }

            // 2. Custom Waste Yield Calculation Query
            const numberMatches = q.match(/\d+/g);
            if ((q.includes("calculate") || q.includes("yield") || q.includes("output for") || q.includes("energy for")) && numberMatches) {
                const customKg = parseInt(numberMatches[0]);
                let mult = 1.2;
                let feedName = "General Organic Scraps";

                if (q.includes("glycerol")) { mult = 2.8; feedName = "Crude Glycerol Refuse"; }
                else if (q.includes("grease") || q.includes("fog") || q.includes("oil")) { mult = 2.5; feedName = "Restaurant Fats, Oils & Grease"; }
                else if (q.includes("blood") || q.includes("slaughterhouse")) { mult = 2.2; feedName = "Slaughterhouse Offal"; }
                else if (q.includes("fish")) { mult = 2.0; feedName = "Fish Scrap Offal"; }
                else if (q.includes("manure")) { mult = 0.75; feedName = "Cattle Manure Slurry"; }
                else if (q.includes("coffee")) { mult = 1.35; feedName = "Spent Coffee Grounds"; }

                const estBiogas = Math.round(customKg * 0.125 * mult);
                const estKwh = Math.round(estBiogas * 2.1 * currentSimulatorState.efficiency);
                const estHomes = Math.round(estKwh / 30);
                const estCo2 = (estKwh * 0.0007).toFixed(2);

                return `<strong>🧮 Custom Waste Yield Analysis:</strong><br><br>` +
                       `Processing <code>${customKg.toLocaleString()} kg</code> of <strong>${feedName}</strong>:<br>` +
                       `• <strong>Biogas (CH₄):</strong> ${estBiogas.toLocaleString()} m³<br>` +
                       `• <strong>Electrical Output:</strong> <code>${estKwh.toLocaleString()} kWh</code><br>` +
                       `• <strong>Household Power:</strong> ${estHomes.toLocaleString()} homes/day<br>` +
                       `• <strong>CO₂ Reduction:</strong> ${estCo2} Tons`;
            }

            // 3. Current Live Telemetry Context
            if (q.includes("simulator") || q.includes("current calculation") || q.includes("live status")) {
                return `<strong>📊 Current Simulator State:</strong><br><br>` +
                       `• <strong>Feed Input:</strong> <code>${currentSimulatorState.wasteKg.toLocaleString()} kg</code> (${(currentSimulatorState.wasteKg/1000).toFixed(2)} Tons)<br>` +
                       `• <strong>Feedstock:</strong> ${currentSimulatorState.wasteTypeName}<br>` +
                       `• <strong>Thermal Mode Efficiency:</strong> ${(currentSimulatorState.efficiency * 100).toFixed(0)}%<br>` +
                       `• <strong>Total Output:</strong> <code>${currentSimulatorState.kwh.toLocaleString()} kWh</code> (${currentSimulatorState.homes} homes powered, ${currentSimulatorState.co2Tons} Tons CO₂ saved)`;
            }

            // 4. Highest Energy Yield Options
            if (q.includes("highest") || q.includes("best feedstock") || q.includes("top yield") || q.includes("most energy")) {
                return `<strong>🔥 Top Energy-Dense Organic Feedstocks (from 100+ DB):</strong><br><br>` +
                       `1. <code>Crude Glycerol Refuse</code> (Density Multiplier: 2.80x)<br>` +
                       `2. <code>Restaurant Fats, Oils & Grease (FOG)</code> (Multiplier: 2.50x)<br>` +
                       `3. <code>Slaughterhouse Blood & Offal</code> (Multiplier: 2.20x)<br>` +
                       `4. <code>Fish Cannery Offal</code> (Multiplier: 2.00x)<br>` +
                       `5. <code>Hatchery Shell & Egg Scrap</code> (Multiplier: 1.80x)<br>` +
                       `6. <code>Palm Oil Mill Effluent (POME)</code> (Multiplier: 1.80x)`;
            }

            // 5. Thermophilic vs Mesophilic Digestion Comparison
            if (q.includes("thermophilic") || q.includes("mesophilic") || q.includes("temperature") || q.includes("thermal")) {
                return `<strong>🌡️ Digestion Thermal Modes Comparison:</strong><br><br>` +
                       `• <strong>Mesophilic (30°C - 42°C):</strong> Operates at moderate temperatures. Highly stable, lower parasitic energy demand, standard bacterial diversity.<br>` +
                       `• <strong>Thermophilic (50°C - 60°C):</strong> Eklavya standard mode. Higher reaction kinetics, faster hydraulic retention time (HRT), higher pathogen destruction, and maximized CH₄ yield.<br>` +
                       `• <strong>Hyper-Thermophilic (65°C+):</strong> Rapid destruction of complex lipids and proteins for max yield.`;
            }

            // 6. How System Works
            if (q.includes("how") && (q.includes("work") || q.includes("digestion") || q.includes("convert") || q.includes("process"))) {
                return `<strong>⚙️ Anaerobic Digestion Process:</strong><br><br>` +
                       `1. <strong>Hydrolysis:</strong> Complex polymers (carbohydrates, lipids, proteins) are broken down into simple sugars and amino acids.<br>` +
                       `2. <strong>Acidogenesis & Acetogenesis:</strong> Bacteria convert simple compounds into volatile fatty acids (VFAs) and acetic acid.<br>` +
                       `3. <strong>Methanogenesis:</strong> Methanogenic archaea convert acetic acid and hydrogen into Methane (CH₄) and Carbon Dioxide (CO₂).<br>` +
                       `4. <strong>Power Conversion:</strong> Methane is routed through pure sine grid-tied inverters delivering AC electricity to the grid.`;
            }

            // 7. Coding & Technical Queries
            if (q.includes("code") || q.includes("python") || q.includes("javascript") || q.includes("html") || q.includes("api") || q.includes("sensor")) {
                return `<strong>💻 Technical Implementation Note:</strong><br><br>` +
                       `The Eklavya core uses microcontrollers (ESP32/STM32) running C++ embedded loops for NDIR gas composition sensors and MODBUS/RS485 communication with power inverters. Dashboard updates are processed via real-time WebSocket telemetry connections.`;
            }

            // 8. General Greetings
            if (q.includes("hello") || q.includes("hi") || q.includes("hey") || q.includes("greetings")) {
                return `Hello! How can I assist you with clean energy, anaerobic digestion, data analysis, or general technical topics today?`;
            }

            // 9. Comprehensive General Knowledge Fallback
            return `I have analyzed your query: <em>"${userText}"</em>.<br><br>` +
                   `As the <strong>Eklavya AI Core</strong>, I can help you with system telemetry, chemical digestion stages, 100+ feedstock energy yields, embedded microcontrollers, mathematical calculations, and clean energy optimization.<br><br>` +
                   `Feel free to ask a specific question, for example:<br>` +
                   `• <code>"Calculate output for 20000 kg of spent coffee grounds"</code><br>` +
                   `• <code>"What is 1540 * 32?"</code><br>` +
                   `• <code>"Explain methanogenesis"</code>`;
        }

        window.onload = function() {
            renderLocations();
            updateMetrics();
        };
    </script>
</body>
</html>
