# synaptronic-website
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title data-en="Synaptronic Health: Non-Invasive Neuro-Rehab" data-hi="सिनेप्ट्रॉनिक हेल्थ: नॉन-इनवेसिव न्यूरो-रिहैब" data-te="సినాప్ట్రానిక్ హెల్త్: నాన్-ఇన్వాసివ్ న్యూరో-రిహాబ్">Synaptronic Health: Non-Invasive Neuro-Rehab</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    
    <style>
        /* --- BLACK AND BLUE THEME CSS STYLING --- */
        :root {
            --primary-color: #4285f4; /* Main Blue */
            --secondary-color: #4dd0e1; /* Cyan Accent */
            --text-light: #f1f3f4;
            --text-dark: #3c4043;
            --background-dark: #212121;
            --background-lighter: #333333;
            --background-black: #121212;
            --font-family: 'Roboto', sans-serif;
        }

        html { scroll-behavior: smooth; }
        body {
            font-family: var(--font-family);
            line-height: 1.6;
            margin: 0;
            padding: 0;
            color: var(--text-light);
            background-color: var(--background-dark);
        }

        /* Navigation (Fixed at top) */
        nav {
            background: var(--background-black);
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.7);
            position: fixed; 
            width: 100%;
            top: 0;
            z-index: 1000;
        }
        .nav-container { display: flex; justify-content: space-between; align-items: center; padding: 15px 5%; max-width: 1200px; margin: 0 auto; }
        .logo { font-size: 1.5em; font-weight: 700; color: var(--primary-color); }
        .nav-links a { color: var(--text-light); text-decoration: none; margin-left: 25px; font-weight: 500; transition: color 0.3s; padding: 5px 0; }
        .nav-links a:hover { color: var(--secondary-color); }
        #language-switcher { margin-left: 25px; padding: 5px 10px; background: var(--primary-color); color: white; border: none; border-radius: 5px; cursor: pointer; }

        /* Layout */
        .container { width: 90%; margin: 0 auto; max-width: 1200px; }
        section { padding: 100px 0 80px 0; background-color: var(--background-dark); }
        h2 { font-size: 2.2em; color: var(--primary-color); text-align: center; margin-bottom: 50px; font-weight: 700; position: relative; }
        h2::after { content: ''; display: block; width: 60px; height: 3px; background: var(--secondary-color); margin: 10px auto 0; }
        .sub-header { text-align: center; font-size: 1.2em; color: var(--text-light); margin-bottom: 40px;}

        /* Hero */
        .hero { background: linear-gradient(135deg, var(--background-lighter), var(--background-black)); text-align: center; padding: 180px 0 120px 0; height: auto; display: flex; align-items: center; justify-content: center; }
        .hero h1 { font-size: 3em; color: var(--text-light); margin-bottom: 10px; }

        /* CTA */
        .cta-button { display: inline-block; background: var(--secondary-color); color: var(--background-black); padding: 12px 30px; text-decoration: none; border-radius: 50px; font-size: 1.1em; margin-top: 30px; font-weight: 700; transition: transform 0.3s, box-shadow 0.3s; box-shadow: 0 4px 10px rgba(77, 208, 225, 0.3); }
        .cta-button:hover { transform: translateY(-2px); box-shadow: 0 6px 15px rgba(77, 208, 225, 0.5); }

        /* Why Synaptronic Specific Styling */
        #why-synaptronic { background: var(--background-lighter); }
        .why-point { text-align: left; padding: 25px; border-bottom: 1px solid var(--background-dark); display: flex; align-items: flex-start; gap: 20px;}
        .why-point h3 { color: var(--secondary-color); margin-top: 0; }
        .why-point i { font-size: 2em; color: var(--primary-color); flex-shrink: 0; }
        /* Google Form Specific Button */
        .google-form-btn { background: #ea4335; color: white; margin-top: 40px; padding: 15px 40px; border-radius: 50px; font-size: 1.1em; text-decoration: none; font-weight: 700; display: inline-block; transition: background 0.3s; }
        .google-form-btn:hover { background: #d0392d; }

        /* Products Detail */
        .product-detail { display: flex; align-items: flex-start; margin-bottom: 60px; padding: 30px; background: var(--background-lighter); border-radius: 10px; border-left: 5px solid var(--primary-color); }
        .product-detail:nth-child(even) { flex-direction: row-reverse; border-left: none; border-right: 5px solid var(--primary-color); }
        .product-icon { font-size: 4em; color: var(--primary-color); width: 150px; text-align: center; flex-shrink: 0; padding: 10px; }
        .product-content { flex-grow: 1; padding: 0 40px; }
        .product-content h3 { font-size: 1.8em; color: var(--secondary-color); margin-top: 0; }
        .product-key-points li { margin-bottom: 10px; }

        /* App Deep Dive */
        #app-deep-dive { background: var(--background-black); }
        .feature-grid { display: flex; flex-wrap: wrap; gap: 30px; justify-content: center; margin-top: 40px; }
        .feature-item { flex: 1 1 30%; background: var(--background-lighter); padding: 25px; border-radius: 8px; box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2); border-left: 3px solid var(--secondary-color); }
        .flow-step { display: flex; align-items: center; margin-bottom: 30px; padding: 20px; background: var(--background-dark); border-radius: 8px; border: 1px solid var(--background-lighter); }
        .step-number { font-size: 2em; font-weight: 700; color: var(--secondary-color); margin-right: 20px; }
        .step-content strong { color: var(--primary-color); display: block; margin-bottom: 5px; }

        /* Registration */
        #register { text-align: center; background-color: var(--primary-color); color: white; }
        #register h2::after { background: white; }
        #register form { max-width: 600px; margin: 30px auto 0; padding: 30px; background: var(--background-lighter); border-radius: 10px; box-shadow: 0 0 20px rgba(0, 0, 0, 0.5); }
        #register input[type="email"] { width: 100%; padding: 15px; margin-bottom: 15px; border: 1px solid #ccc; border-radius: 5px; box-sizing: border-box; font-size: 1em; background: white; color: var(--text-dark); }
        #register button { background: var(--secondary-color); color: var(--background-black); border: none; padding: 15px 30px; border-radius: 5px; cursor: pointer; font-size: 1.1em; font-weight: 700; width: 100%; }
        
        /* Footer */
        footer { background: var(--background-black); color: var(--text-light); text-align: center; padding: 30px 0; font-size: 0.9em; }
        footer a { color: var(--secondary-color); text-decoration: none; }
    </style>
</head>
<body>

    <nav>
        <div class="nav-container">
            <div class="logo">SYNAPTRONIC HEALTH</div>
            <div class="nav-links">
                <a href="#home" data-en="Home" data-hi="होम" data-te="హోమ్">Home</a>
                <a href="#products-detail" data-en="Products" data-hi="उत्पाद" data-te="ఉత్పత్తులు">Products</a>
                <a href="#app-deep-dive" data-en="The App" data-hi="ऐप" data-te="యాప్">The App</a>
                <a href="#why-synaptronic" data-en="Why Us?" data-hi="हम क्यों?" data-te="మేము ఎందుకు?">Why Us?</a>
                <select id="language-switcher" onchange="switchLanguage(this.value)">
                    <option value="en">English (EN)</option>
                    <option value="hi">हिन्दी (HI)</option>
                    <option value="te">తెలుగు (TE)</option>
                </select>
                <a href="#register" class="cta-button" style="padding: 8px 15px; margin-left: 30px; border-radius: 5px; font-size: 1em;" data-en="Register" data-hi="पंजीकरण करें" data-te="నమోదు">Register</a>
            </div>
        </div>
    </nav>

    <section class="hero" id="home">
        <div class="container">
            <h1 data-en="Continuous, Personalized Neuro-Rehab in Your Hands." data-hi="आपके हाथों में निरंतर, व्यक्तिगत न्यूरो-रिहैब।" data-te="మీ చేతుల్లో నిరంతర, వ్యక్తిగతీకరించిన న్యూరో-రిహాబ్.">Continuous, Personalized Neuro-Rehab in Your Hands.</h1>
            <p style="font-size: 1.3em;" data-en="We build a caregiver-friendly app for tracking neuro-rehab progress in low-tech, regional settings." data-hi="हम कम-तकनीकी, क्षेत्रीय सेटिंग्स में न्यूरो-रिहैब प्रगति को ट्रैक करने के लिए एक देखभालकर्ता-अनुकूल ऐप बनाते हैं।" data-te="మేము తక్కువ-టెక్, ప్రాంతీయ సెట్టింగ్‌లలో న్యూరో-రిహాబ్ పురోగతిని ట్రాక్ చేయడానికి సంరక్షకుడికి అనుకూలమైన యాప్‌ను రూపొందిస్తాము.">We build a caregiver-friendly app for tracking neuro-rehab progress in low-tech, regional settings.</p>
            <a href="#why-synaptronic" class="cta-button" data-en="Discover Our Purpose →" data-hi="हमारे उद्देश्य की खोज करें →" data-te="మా ఉద్దేశ్యాన్ని కనుగొనండి →">Discover Our Purpose →</a>
        </div>
    </section>
    
    <section id="why-synaptronic">
        <div class="container">
            <h2 data-en="Why Choose Synaptronic?" data-hi="सिनेप्ट्रॉनिक क्यों चुनें?" data-te="సినాప్ట్రానిక్‌ను ఎందుకు ఎంచుకోవాలి?">Why Choose Synaptronic?</h2>
            
            <div class="why-point">
                <i class="fas fa-hand-holding-medical"></i>
                <div>
                    <h3>Purpose: Solving the Access Gap</h3>
                    <p data-en="Synaptronic was founded to solve a critical issue: **Over 70% of neuro-rehab users lack consistent support beyond the clinic**, especially in low-resource, regional areas. Our purpose is to democratize high-quality, continuous rehabilitation." data-hi="सिनेप्ट्रॉनिक की स्थापना एक महत्वपूर्ण समस्या को हल करने के लिए की गई थी: **70% से अधिक न्यूरो-रिहैब उपयोगकर्ताओं में क्लिनिक से परे लगातार समर्थन की कमी है**, खासकर कम संसाधन वाले, क्षेत्रीय क्षेत्रों में। हमारा उद्देश्य उच्च गुणवत्ता वाले, निरंतर पुनर्वास को लोकतांत्रिक बनाना है।" data-te="సినాప్ట్రానిక్ ఒక క్లిష్టమైన సమస్యను పరిష్కరించడానికి స్థాపించబడింది: **70% కంటే ఎక్కువ న్యూరో-రిహాబ్ వినియోగదారులు క్లినిక్‌కు మించి స్థిరమైన మద్దతును కలిగి ఉండరు**, ముఖ్యంగా తక్కువ వనరులున్న, ప్రాంతీయ ప్రాంతాలలో. మా ఉద్దేశ్యం అధిక నాణ్యత గల, నిరంతర పునరావాసాన్ని ప్రజాస్వామ్యం చేయడం.">Synaptronic was founded to solve a critical issue: **Over 70% of neuro-rehab users lack consistent support beyond the clinic**, especially in low-resource, regional areas. Our purpose is to democratize high-quality, continuous rehabilitation.</p>
                </div>
            </div>
            
            <div class="why-point">
                <i class="fas fa-compass"></i>
                <div>
                    <h3>Unique Focus: Caregiver-Centric Design</h3>
                    <p data-en="We prioritize the family member as the primary user. Our app features **vernacular UX** (regional languages) and **offline functionality**, making complex neuro-rehab achievable for any caregiver, regardless of technical literacy or internet quality." data-hi="हम प्राथमिक उपयोगकर्ता के रूप में परिवार के सदस्य को प्राथमिकता देते हैं। हमारा ऐप **क्षेत्रीय UX** (क्षेत्रीय भाषाएँ) और **ऑफ़लाइन कार्यक्षमता** प्रदान करता है, जिससे तकनीकी साक्षरता या इंटरनेट गुणवत्ता की परवाह किए बिना किसी भी देखभालकर्ता के लिए जटिल न्यूरो-रिहैब प्राप्त करना संभव हो जाता है।" data-te="మేము కుటుంబ సభ్యుడిని ప్రాథమిక వినియోగదారుగా పరిగణిస్తాము. మా యాప్ **ప్రాంతీయ UX** (ప్రాంతీయ భాషలు) మరియు **ఆఫ్‌లైన్ కార్యాచరణను** కలిగి ఉంది, సాంకేతిక అక్షరాస్యత లేదా ఇంటర్నెట్ నాణ్యతతో సంబంధం లేకుండా ఏదైనా సంరక్షకుడికి క్లిష్టమైన న్యూరో-రిహాబ్‌ను సాధించదగినదిగా చేస్తుంది.">We prioritize the family member as the primary user. Our app features **vernacular UX** (regional languages) and **offline functionality**, making complex neuro-rehab achievable for any caregiver, regardless of technical literacy or internet quality.</p>
                </div>
            </div>

            <div class="why-point">
                <i class="fas fa-robot"></i>
                <div>
                    <h3>Advanced & Objective Tracking</h3>
                    <p data-en="By combining our app with a conceptual **Non-Invasive Neuro-Sensor** and an **AI Engine**, we provide objective outcome data. This data proves progress to insurers and clinicians, ensuring better continuity of care and validation of therapy." data-hi="हमारे ऐप को एक वैचारिक **गैर-इनवेसिव न्यूरो-सेंसर** और एक **AI इंजन** के साथ जोड़कर, हम वस्तुनिष्ठ परिणाम डेटा प्रदान करते हैं। यह डेटा बीमाकर्ताओं और चिकित्सकों को प्रगति साबित करता है, जिससे देखभाल की बेहतर निरंतरता और चिकित्सा का सत्यापन सुनिश्चित होता है।" data-te="మా యాప్‌ను సంభావిత **నాన్-ఇన్వాసివ్ న్యూరో-సెన్సార్** మరియు **AI ఇంజిన్‌తో** కలపడం ద్వారా, మేము లక్ష్యం ఫలితాల డేటాను అందిస్తాము. ఈ డేటా పురోగతిని భీమా సంస్థలు మరియు వైద్యులకు రుజువు చేస్తుంది, మెరుగైన సంరక్షణ నిరంతరాయత మరియు చికిత్స యొక్క ధృవీకరణను నిర్ధారిస్తుంది.">By combining our app with a conceptual **Non-Invasive Neuro-Sensor** and an **AI Engine**, we provide objective outcome data. This data proves progress to insurers and clinicians, ensuring better continuity of care and validation of therapy.</p>
                </div>
            </div>
            
            <div style="text-align: center;">
                <a href="https://docs.google.com/forms/d/e/1FAIpQLSeDAe4tp_LJkLPcNGye8g4NvmFMuOiH0rfbbifZMtTRyk6x8A/viewform?usp=header" target="_blank" class="google-form-btn" data-en="Give Us Your Opinion (Google Form) →" data-hi="हमें अपनी राय दें (गूगल फॉर्म) →" data-te="మీ అభిప్రాయం ఇవ్వండి (గూగుల్ ఫారం) →">Give Us Your Opinion (Google Form) →</a>
                <p style="margin-top: 15px; font-size: 0.9em; color: var(--secondary-color);">*Note: The form will require a valid email login to submit a response.</p>
            </div>
        </div>
    </section>


    <section id="products-detail">
        <div class="container">
            <h2>Our Products and Core Technology</h2>
            <p class="sub-header">A unified system combining hardware, software, and intelligence for complete neuro-rehab care.</p>

            <div class="product-detail">
                <div class="product-icon"><i class="fas fa-mobile-alt"></i></div>
                <div class="product-content">
                    <h3>1. Synaptronic Mobile Application (The Interface)</h3>
                    <p>This is the primary tool for the caregiver and patient. Built on a **Flutter** framework, it ensures compatibility and performance across various low-end and high-end mobile devices, crucial for regional adoption.</p>
                    <p>Its core function is to deliver and log personalized therapy plans outside the clinic.</p>
                    <h4>Key Features & Uses:</h4>
                    <ul class="product-key-points">
                        <li>**Vernacular UX:** Displays all instructions and prompts in local languages (Hindi/Telugu) with large, simple fonts.</li>
                        <li>**Offline-First:** Critical functionality is local-only, using an embedded database to queue data when internet is weak.</li>
                        <li>**Guided Tracking:** Uses minimal taps to log adherence, transforming complex data entry into a simple "Yes/No" or "Count" action for the caregiver.</li>
                    </ul>
                </div>
            </div>

            <div class="product-detail">
                <div class="product-icon"><i class="fas fa-headset"></i></div>
                <div class="product-content">
                    <h3>2. Non-Invasive Neuro-Sensor (The Tracker)</h3>
                    <p>A conceptual, easy-to-wear accessory designed to be paired with the app. This device is the **objective data source**, allowing clinicians to move beyond simple adherence logs to actual physiological response data.</p>
                    <p>It provides continuous feedback during exercises, ensuring quality of movement and engagement.</p>
                    <h4>Key Technology & Uses:</h4>
                    <ul class="product-key-points">
                        <li>**Non-Invasive Monitoring:** Captures neurological or physiological signals (e.g., muscle activity, movement range) without needing complex clinical setup.</li>
                        <li>**Bluetooth/Low Energy Sync:** Efficiently sends small packets of objective data directly to the mobile app for local storage.</li>
                        <li>**Objective Outcome Metrics:** Translates patient effort into quantifiable data points (e.g., tremor reduction, grasp strength) for insurance and clinical reporting.</li>
                    </ul>
                </div>
            </div>

            <div class="product-detail">
                <div class="product-icon"><i class="fas fa-brain"></i></div>
                <div class="product-content">
                    <h3>3. AI Personalized Healthcare Engine (The Brain)</h3>
                    <p>This is the cloud-based intelligence system (utilizing **AWS/Firebase**). It ingests the synced data from the app and sensor to inform future treatment and motivation.</p>
                    <p>It closes the feedback loop, personalizing therapy in ways human clinicians often cannot manage in a high-volume setting.</p>
                    <h4>Key Functions:</h4>
                    <ul class="product-key-points">
                        <li>**Personalized Modifications:** Uses Machine Learning to analyze adherence and neuro-sensor data, recommending subtle, precise adjustments to the patient’s next week of therapy.</li>
                        <li>**Predictive Nudges:** Triggers automated, localized motivational alerts to the caregiver (e.g., "Ramesh needs a 5-minute break now based on his sensor readings").</li>
                        <li>**Clinical Dashboard:** Provides graphical data visualizations for clinics and insurers, demonstrating tangible progress and validating the need for continued care.</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <section id="app-deep-dive">
        <div class="container">
            <h2>The App: Uses and Workflow</h2>
            
            <h3>Core Uses & Benefits of the App</h3>
            <div class="feature-grid">
                <div class="feature-item">
                    <i class="fas fa-users"></i>
                    <h3>Empowering Caregivers</h3>
                    <p>Simplifies complex therapy into daily, actionable tasks using **vernacular languages**, reducing the burden and stress on family members.</p>
                </div>
                <div class="feature-item">
                    <i class="fas fa-satellite-dish"></i>
                    <h3>Ensuring Continuity (Offline First)</h3>
                    <p>Guarantees that therapy tracking never stops, regardless of weak rural internet. Data is saved locally and **auto-syncs** when a connection is found.</p>
                </div>
                <div class="feature-item">
                    <i class="fas fa-chart-line"></i>
                    <h3>Objective Progress Tracking</h3>
                    <p>The app serves as the interface to log adherence and, conceptually, to integrate with the Neuro-Sensor, providing **clear outcome data** for clinicians and insurers.</p>
                </div>
            </div>

            <h3 style="text-align: center; margin-top: 60px; color: var(--primary-color);">How the App Works: Step-by-Step Workflow</h3>
            <div class="flow-step">
                <div class="step-number">1</div>
                <div class="step-content">
                    <strong>Personalized Plan Delivery</strong>
                    <p>The app downloads the patient's daily exercises from the cloud (when online) and stores them. Instructions are displayed in large text and the **regional language (e.g., Telugu/Hindi)**.</p>
                </div>
            </div>

            <div class="flow-step">
                <div class="step-number">2</div>
                <div class="step-content">
                    <strong>Offline Session Execution</strong>
                    <p>The caregiver starts the session. All timers, counts, and prompts function without requiring live internet. The app confirms: **"Data Saved Locally."**</p>
                </div>
            </div>

            <div class="flow-step">
                <div class="step-number">3</div>
                <div class="step-content">
                    <strong>Simple Data Logging</strong>
                    <p>Instead of detailed forms, the caregiver taps a large **"Completed"** button or inputs a simple count. Objective sensor data (if connected) is logged automatically in the background.</p>
                </div>
            </div>

            <div class="flow-step">
                <div class="step-number">4</div>
                <div class="step-content">
                    <strong>AI Nudge and Guidance</strong>
                    <p>The AI Engine processes the local adherence data and provides immediate, context-aware motivational audio/text prompts in the local language, acting as a virtual assistant.</p>
                </div>
            </div>

            <div class="flow-step">
                <div class="step-number">5</div>
                <div class="step-content">
                    <strong>Automatic Sync to Clinic</strong>
                    <p>Upon detecting a stable connection (e.g., WiFi at the clinic), the app silently and automatically uploads all accumulated local session data to the clinician's dashboard for review.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="leadership">
        <div class="container">
            <h2 data-en="Our Leadership" data-hi="हमारा नेतृत्व" data-te="మా నాయకత్వం">Our Leadership</h2>
            <div class="grid team-members" style="display: flex; flex-wrap: wrap; justify-content: center; gap: 30px;">
                <div class="card team-member" style="flex: 1 1 300px; background: var(--background-lighter); padding: 30px; border-radius: 10px; text-align: center; border-top: 3px solid var(--primary-color);">
                    <img src="https://via.placeholder.com/120?text=CEO" alt="Sai Harshan Adapa">
                    <h4 data-en="Sai Harshan Adapa" data-hi="साईं हर्षण अदपा" data-te="సాయి హర్షన్ అడపా">Sai Harshan Adapa</h4>
                    <p data-en="Chief Executive Officer (CEO)" data-hi="मुख्य कार्यकारी अधिकारी (सीईओ)" data-te="చీఫ్ ఎగ్జిక్యూటివ్ ఆఫీసర్ (CEO)">Chief Executive Officer (CEO)</p>
                    <i class="fas fa-handshake"></i> <span data-en="Vision & Strategy" data-hi="दृष्टि और रणनीति" data-te="దార్శనికత & వ్యూహం">Vision & Strategy</span>
                </div>
                <div class="card team-member" style="flex: 1 1 300px; background: var(--background-lighter); padding: 30px; border-radius: 10px; text-align: center; border-top: 3px solid var(--primary-color);">
                    <img src="https://via.placeholder.com/120?text=CFO" alt="Maratha Veera Manikanta">
                    <h4 data-en="Maratha Veera Manikanta" data-hi="मराठा वीरा मणिकंट" data-te="మరాఠ వీర మణికంట">Maratha Veera Manikanta</h4>
                    <p data-en="Chief Financial Officer (CFO)" data-hi="मुख्य वित्तीय अधिकारी (सीएफओ)" data-te="చీఫ్ ఫైనాన్షియల్ ఆఫీసర్ (CFO)">Chief Financial Officer (CFO)</p>
                    <i class="fas fa-chart-bar"></i> <span data-en="Finance & Operations" data-hi="वित्त और संचालन" data-te="ఫైనాన్స్ & ఆపరేషన్స్">Finance & Operations</span>
                </div>
                <div class="card team-member" style="flex: 1 1 300px; background: var(--background-lighter); padding: 30px; border-radius: 10px; text-align: center; border-top: 3px solid var(--primary-color);">
                    <img src="https://via.placeholder.com/120?text=CTO" alt="Pejja Sai Rishi Kumar Reddy">
                    <h4 data-en="Pejja Sai Rishi Kumar Reddy" data-hi="पेज्जा साई ऋषि कुमार रेड्डी" data-te="పేజ్జా సాయి రిషి కుమార్ రెడ్డి">Pejja Sai Rishi Kumar Reddy</h4>
                    <p data-en="Chief Technology Officer (CTO)" data-hi="मुख्य प्रौद्योगिकी अधिकारी (सीटीओ)" data-te="చీఫ్ టెక్నాలజీ ఆఫీసర్ (CTO)">Chief Technology Officer (CTO)</p>
                    <i class="fas fa-code"></i> <span data-en="Product Development & Tech Stack" data-hi="उत्पाद विकास और तकनीकी स्टैक" data-te="ఉత్పత్తి అభివృద్ధి & టెక్ స్టాక్">Product Development & Tech Stack</span>
                </div>
            </div>
        </div>
    </section>

    <section id="register">
        <div class="container">
            <h2 data-en="Join Our Journey" data-hi="हमारी यात्रा में शामिल हों" data-te="మా ప్రయాణంలో చేరండి">Join Our Journey</h2>
            <p style="font-size: 1.1em; margin-bottom: 30px; color: var(--text-light);" data-en="Register below to receive updates on our pilot programs and investment opportunities." data-hi="हमारे पायलट कार्यक्रमों और निवेश के अवसरों पर अपडेट प्राप्त करने के लिए नीचे पंजीकरण करें।" data-te="మా పైలట్ ప్రోగ్రామ్‌లు మరియు పెట్టుబడి అవకాశాలపై అప్‌డేట్‌లను పొందడానికి క్రింద నమోదు చేసుకోండి.">Register below to receive updates on our pilot programs and investment opportunities.</p>
            
            <form id="registration-form" onsubmit="handleRegistration(event)">
                <input type="email" id="reg-email" name="Email" placeholder="Enter your email address" required>
                <button type="submit" data-en="Register Now →" data-hi="अभी पंजीकरण करें →" data-te="ఇప్పుడే నమోదు చేసుకోండి →">Register Now →</button>
            </form>
            <p id="reg-success-message" style="margin-top: 20px; color: var(--secondary-color); font-size: 1.2em; display: none; font-weight: 700;">
                Thanks for registration, further updates will be conveyed through mail.
            </p>
            <p style="margin-top: 30px; color: var(--text-light);" data-en="General Inquiries: " data-hi="सामान्य पूछताछ: " data-te="సాధారణ విచారణలు: ">General Inquiries: <a href="mailto:synaptronic.io@gmail.com" style="color: var(--secondary-color);">synaptronic.io@gmail.com</a></p>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2025 Synaptronic Health. All rights reserved.</p>
            <p data-en="Email: synaptronic.io@gmail.com | Conceptual Domain: SynaptronicIO.in" data-hi="ईमेल: synaptronic.io@gmail.com | वैचारिक डोमेन: SynaptronicIO.in" data-te="ఇమెయిల్: synaptronic.io@gmail.com | సంభావిత డొమైన్: SynaptronicIO.in">Email: <a href="mailto:synaptronic.io@gmail.com">synaptronic.io@gmail.com</a> | Conceptual Domain: **SynaptronicIO.in**</p>
        </div>
    </footer>

    <script>
        // --- JAVASCRIPT FOR LANGUAGE SWITCHING & REGISTRATION ---
        
        const languageData = {
            'en': { 'home_h1': "Continuous, Personalized Neuro-Rehab in Your Hands.", 'home_p': "We build a caregiver-friendly app for tracking neuro-rehab progress in low-tech, regional settings.", 'reg_success_msg': "Thanks for registration, further updates will be conveyed through mail." },
            'hi': { 'home_h1': "आपके हाथों में निरंतर, व्यक्तिगत न्यूरो-रिहैब।", 'home_p': "हम कम-तकनीकी, क्षेत्रीय सेटिंग्स में न्यूरो-रिहैब प्रगति को ट्रैक करने के लिए एक देखभालकर्ता-अनुकूल ऐप बनाते हैं।", 'reg_success_msg': "पंजीकरण के लिए धन्यवाद, आगे के अपडेट मेल के माध्यम से सूचित किए जाएंगे।" },
            'te': { 'home_h1': "మీ చేతుల్లో నిరంతర, వ్యక్తిగతీకరించిన న్యూరో-రిహాబ్.", 'home_p': "మేము తక్కువ-టెక్, ప్రాంతీయ సెట్టింగ్‌లలో న్యూరో-రిహాబ్ పురోగతిని ట్రాక్ చేయడానికి సంరక్షకుడికి అనుకూలమైన యాప్‌ను రూపొందిస్తాము.", 'reg_success_msg': "నమోదు చేసుకున్నందుకు ధన్యవాదాలు, తదుపరి అప్‌డేట్‌లు మెయిల్ ద్వారా తెలియజేయబడతాయి." }
        };

        function switchLanguage(lang) {
            document.querySelectorAll('[data-en]').forEach(element => {
                const translation = element.getAttribute(`data-${lang}`);
                if (translation !== null) {
                    element.innerHTML = translation;
                }
            });

            document.querySelector('#home h1').innerHTML = languageData[lang].home_h1;
            document.querySelector('#home p').innerHTML = languageData[lang].home_p;
            document.getElementById('reg-success-message').textContent = languageData[lang].reg_success_msg;
            document.title = document.querySelector('title').getAttribute(`data-${lang}`);
        }

        function handleRegistration(event) {
            event.preventDefault(); 
            const email = document.getElementById('reg-email').value;
            const currentLangCode = document.getElementById('language-switcher').value;
            const langContent = languageData[currentLangCode];

            // Display Success Message (Non-interactive)
            const successMsgElement = document.getElementById('reg-success-message');
            successMsgElement.style.display = 'block';
            successMsgElement.textContent = langContent.reg_success_msg;

            // Conceptual mail simulation
            console.log(`Registration successful for: ${email}. The user will receive an email from synaptronic.io@gmail.com with the subject: "Thanks for registering for Synaptronic Health!"`);
            
            // Clear the form and hide the message after a delay
            document.getElementById('registration-form').reset();
            setTimeout(() => {
                successMsgElement.style.display = 'none';
            }, 7000); 
        }

        document.addEventListener('DOMContentLoaded', () => {
            switchLanguage('en'); 
        });
    </script>
</body>
</html>
