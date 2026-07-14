import React, { useState, useEffect } from 'react';

// Multilingual Translation Matrix optimized for Local Plumber SEO, Lead Gen, and Upfront Stripe Checkout
const translations = {
  en: {
    heroTag: "Google Business Profile Optimization for Emergency Plumbers",
    heroTitle: "Rank Higher on Google Maps. Get More Emergency Plumbing Calls.",
    heroSub: "We optimize your Google Business Profile so local homeowners find you first during an active leak or a burst pipe. Dominate local search engine results and secure more booked jobs.",
    ctaBuy: "Begin Instantly ($650)",
    ctaAudit: "Or Get Your Full Free Audit Here",
    section1Title: "What's Included In Our Complete GBP Optimization Service",
    section2Title: "What High Google Maps Rankings Do For Your Plumbing Business",
    formTitle: "Claim Your Full Free Local Plumbing SEO Audit",
    formSub: "Prefer to get proof first? Fill out your details below and we will send you a complete diagnostic checklist of your local map pack position 100% free.",
    metaTitle: "Emergency Plumber GBP Optimization | Rank Higher On Google Maps",
    fields: { name: "Company Name", phone: "Public Phone Number", web: "Website URL" },
    submitButton: "Get My Full Free Audit Now",
    stripeLink: "https://stripe.com", // Replace with your real Stripe payment link
    services: [
      { id: "s1", title: "Profile Optimization", label: "Profile Optimization > Helps your business appear higher in Google Maps.", desc: "Complete Google Business Profile audit, business information optimization, and business description rewrite to clear your profile completeness check.", imgUrl: "https://unsplash.com", imgAlt: "Google Maps Plumber Ranking Optimization dashboard" },
      { id: "s2", title: "Search Visibility", label: "Search Visibility > Increases visibility. Makes it easier for customers to find you.", desc: "Primary & secondary category optimization, service area tuning, 24/7 hours setup, and strategic emergency keyword optimization for terms like 'Emergency Plumber Near Me'.", imgUrl: "https://unsplash.com", imgAlt: "Emergency Plumbing Keywords optimization engine" },
      { id: "s3", title: "Customer Trust", label: "Customer Trust > Improves trust and credibility, leading to more customers.", desc: "Interactive plumbing Q&A optimization, custom review acquisition strategy layout, and absolute NAP (Name, Address, Phone) consistency checks across local citations.", imgUrl: "https://unsplash.com", imgAlt: "Plumbing Trust Badges and local business review schema" },
      { id: "s4", title: "Competitive Advantage", label: "Competitive Advantage > Generates more calls, customers, and booked jobs.", desc: "In-depth regional competitor analysis, duplicate listing sweeps, attribute optimization, and a final optimization report to help you win local lead share.", imgUrl: "https://unsplash.com", imgAlt: "Competitor Market Share Analytics local marketing reporting" }
    ],
    outcomes: [
      "Helps your emergency plumbing business appear much higher in Google Maps.",
      "Makes it easier for desperate local customers with active leaks to call you.",
      "Increases continuous search visibility for high-ticket commercial plumbing calls.",
      "Improves digital trust metrics, customer reviews, and neighborhood authority.",
      "Generates more high-intent direct phone calls, customers, and booked service jobs."
    ]
  },
  nl: {
    heroTag: "Google Mijn Bedrijf Optimalisatie voor Spoedloodgieters",
    heroTitle: "Rank Hoger in Google Maps. Ontvang Direct Meer Spoedaanvragen.",
    heroSub: "Wij optimaliseren uw Google-bedrijfsprofiel zodat huiseigenaren in nood u als eerste bellen bij een lekkage of gesprongen leiding. Domineer lokale zoekresultaten.",
    ctaBuy: "Begin Direct (€650)",
    ctaAudit: "Of Ontvang Hier Uw Volledige Gratis Audit",
    section1Title: "Wat Is Inbegrepen In Onze Volledige GBP Optimalisatie Service",
    section2Title: "Wat Hogere Google Maps Posities Doen Voor Uw Loodgietersbedrijf",
    formTitle: "Vraag Uw Volledige Gratis Loodgieters SEO Audit Aan",
    formSub: "Liever eerst bewijs zien? Vul uw gegevens hieronder in en we sturen u een volledig gratis diagnoserapport van uw positie in de lokale kaartresultaten.",
    metaTitle: "Spoedloodgieter GBP Optimalisatie | Rank Hoger In Google Maps",
    fields: { name: "Bedrijfsnaam", phone: "Telefoonnummer", web: "Website URL" },
    submitButton: "Ontvang Nu Mijn Volledige Gratis Audit",
    stripeLink: "https://stripe.com", // Vervang door uw echte Stripe-betaallink
    services: [
      { id: "s1", title: "Profiel Optimalisatie", label: "Profiel Optimalisatie > Helpt uw bedrijf hoger te verschijnen in Google Maps.", desc: "Volledige Google-bedrijfsprofiel audit, bedrijfsinformatie optimalisatie en het herschrijven van uw bedrijfsomschrijving voor een 100% volledigheidscontrole.", imgUrl: "https://unsplash.com", imgAlt: "Google Maps Loodgieter Ranking Vermelding Optimalisatie" },
      { id: "s2", title: "Zoekzichtbaarheid", label: "Zoekzichtbaarheid > Verhoogt uw online bereik. Maakt het makkelijker voor klanten om u te vinden.", desc: "Optimalisatie van primaire & secundaire categorieën, servicegebied afbakenen, 24/7 urenconfiguratie en spoed-zoekwoordinjectie voor termen zoals 'Spoedloodgieter Dringend'.", imgUrl: "https://unsplash.com", imgAlt: "Spoed Loodgieter Zoekwoorden Dashboard" },
      { id: "s3", title: "Klantvertrouwen", label: "Klantvertrouwen > Verbetert online vertrouwen en autoriteit, wat leidt naar meer opdrachten.", desc: "Optimalisatie van de Google Q&A sectie, een gerichte strategie voor snelle review-acquisitie en een absolute NAP (Naam, Adres, Telefoon) consistentiecontrole.", imgUrl: "https://unsplash.com", imgAlt: "Loodgieters Vertrouwensbadges en Review Schema" },
      { id: "s4", title: "Concurrentievoordeel", label: "Concurrentievoordeel > Genereert meer directe oproepen, klanten en geboekte klussen.", desc: "Diepgaande regionale concurrentieanalyse, opschonen van dubbele of valse vermeldingen, attribuutoptimalisatie en een definitief optimalisatierapport.", imgUrl: "https://unsplash.com", imgAlt: "Lokale Concurrentie Analyse Loodgieters" }
    ],
    outcomes: [
      "Helps uw loodgietersbedrijf aanzienlijk hoger te verschijnen in Google Maps.",
      "Maakt het makkelijker voor klanten met acute lekkages om u direct mobiel te bellen.",
      "Verhoogt de online vindbaarheid voor winstgevende spoedopdrachten.",
      "Verbetert uw online reputatie, Google beoordelingen en lokale betrouwbaarheid.",
      "Genereert meer directe telefonische oproepen, nieuwe klanten en geboekte klussen."
    ]
  }
};

export default function LandingPage() {
  const [lang, setLang] = useState('en');
  const [formData, setFormData] = useState({ name: '', phone: '', web: '' });

  useEffect(() => {
    const savedLang = localStorage.getItem('user-lang');
    let currentLang = 'en';
    if (savedLang && ['en', 'nl'].includes(savedLang)) { currentLang = savedLang; }
    setLang(currentLang);
    document.title = translations[currentLang].metaTitle;
  }, []);

  const handleLangChange = (newLang) => {
    setLang(newLang);
    localStorage.setItem('user-lang', newLang);
    document.title = translations[newLang].metaTitle;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    alert(lang === 'en' ? 'Audit request submitted successfully!' : 'Audit-aanvraag succesvol ingediend!');
    setFormData({ name: '', phone: '', web: '' });
  };

  const t = translations[lang] || translations.en;

  return (
    <div className="min-h-screen bg-slate-50 font-sans antialiased text-slate-900">
      
      {/* Navigation */}
      <nav className="sticky top-0 z-50 bg-white border-b border-slate-200 px-6 py-4 flex justify-between items-center shadow-sm">
        <div className="font-bold text-xl text-blue-600 flex items-center gap-2"><span>🔧 PlumberSEO Pro</span></div>
        <select value={lang} onChange={(e) => handleLangChange(e.target.value)} className="border border-slate-300 rounded px-3 py-1.5 bg-white text-sm font-medium text-slate-700 focus:outline-none focus:ring-2 focus:ring-blue-500">
          <option value="en">English</option>
          <option value="nl">Nederlands</option>
        </select>
      </nav>

      {/* Hero Section */}
      <header className="max-w-7xl mx-auto px-6 py-16 lg:py-24 text-center">
        <span className="inline-block text-blue-600 font-semibold tracking-wide uppercase text-sm mb-4 bg-blue-50 px-3 py-1 rounded-full">{t.heroTag}</span>
        <h1 className="text-4xl lg:text-6xl font-extrabold tracking-tight text-slate-900 mb-6">{t.heroTitle}</h1>
        <p className="max-w-3xl mx-auto text-lg lg:text-xl text-slate-600 mb-10 leading-relaxed">{t.heroSub}</p>
        <div className="flex flex-col sm:flex-row justify-center items-center gap-4">
          <a href={t.stripeLink} target="_blank" rel="noopener noreferrer" className="w-full sm:w-auto text-center bg-blue-600 hover:bg-blue-700 text-white font-bold px-8 py-4 rounded-xl shadow-lg transition duration-200">{t.ctaBuy}</a>
          <a href="#audit-form" className="w-full sm:w-auto text-center bg-slate-200 hover:bg-slate-300 text-slate-800 font-semibold px-8 py-4 rounded-xl transition duration-200">{t.ctaAudit}</a>
        </div>
      </header>

      {/* Services Grid Section */}
