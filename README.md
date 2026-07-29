# Event-Planning-Agent
An AI-powered Event Planning Agent that helps users organize events by creating personalized schedules, managing budgets, recommending venues, generating task lists, and providing smart planning suggestions using Google Gemini AI.
# Install the latest Google GenAI SDK
!pip install -q -U google-genai

# Import the Google GenAI library
from google import genai

# Create a Gemini client using your API key
client = genai.Client(api_key="YOUR_API_KEY")


# Function to generate an AI-based event plan
def event_planning_agent():

    # Display application title
    print("=" * 60)
    print("🎉 AI Event Planning Agent")
    print("=" * 60)

    # Collect event details from the user
    event_type = input("Event Type (Birthday/Workshop/Conference/College Fest/Seminar): ")
    attendees = input("Number of Attendees: ")
    budget = input("Available Budget ($): ")
    location = input("Location: ")
    date = input("Event Date: ")

    # Create a prompt for the Gemini AI model
    prompt = f"""
You are an expert Event Planning Assistant.

Create a complete event plan.

Event Details:

Event Type: {event_type}
Number of Attendees: {attendees}
Budget: ${budget}
Location: {location}
Date: {date}

Generate the response in the following format.

1. Event Overview
2. Venue Planning
3. Estimated Budget Breakdown
4. Complete Checklist
5. Invitation Management
6. Equipment Requirements
7. Timeline Before Event
8. Timeline On Event Day
9. Risk Management Tips
10. Customized Recommendations

Use bullet points.
Keep the plan professional and easy to understand.
"""

    # Send the prompt to the Gemini model
    response = client.models.generate_content(
        model="gemini-3.5-flash",   # Replace with a model available for your API key if needed
        contents=prompt
    )

    # Display the generated event plan
    print("\n")
    print("=" * 60)
    print("EVENT PLAN")
    print("=" * 60)
    print(response.text)


# Run the Event Planning Agent
event_planning_agent()

OUTPUT:

🎉 AI Event Planning Agent

Event Type (Birthday/Workshop/Conference/College Fest/Seminar): Seminar
Number of Attendees: 100
Available Budget ($): 5000
Location: Hyderabad
Event Date: 18 Aug 2025



EVENT PLAN

Here is your comprehensive, professional event plan tailored for your seminar in Hyderabad.



### 1. Event Overview
*   **Event Type:** Professional/Corporate Seminar
*   **Theme:** "Innovations Shaping the Future" (Adaptable based on industry)
*   **Target Audience:** Hyderabad-based professionals, entrepreneurs, and academics
*   **Expected Attendees:** 100 guests
*   **Date:** Monday, 18 August 2025
*   **Location:** Hyderabad, India
*   **Total Budget:** $5,000 USD (Approx. ₹4,15,000 INR)



### 2. Venue Planning
*   **Recommended Venues (Hyderabad):**
    *   *Option 1 (Premium & Tech-focused):* **T-Hub 2.0 (Madhapur)** – Ideal for tech/startup-focused seminars with state-of-the-art in-house AV.
    *   *Option 2 (Corporate & Centrally Located):* **The Golkonda Hotel (Masab Tank)** – Accessible location for commuters from both Secunderabad and Hitec City.
    *   *Option 3 (Budget-Friendly Luxury):* **Fortune Park Vallabha (Banjara Hills)** – Excellent banquet halls that comfortably accommodate 100 pax with high-quality catering.
*   **Selection Criteria met:**
    *   Capacity for 100-120 pax in "Theater" or "Cluster" seating style.
    *   Strong Wi-Fi connectivity and power backup (essential for Hyderabad).
    *   Sufficient parking space and proximity to Metro stations.



### 3. Estimated Budget Breakdown ($5,000)

| Category | Description | Estimated Cost (USD) | Estimated Cost (INR) |
| :--- | :--- | :--- | :--- |
| **Venue & Catering** | Hall rental, Buffet Lunch, 2 Tea/Coffee breaks with local snacks (100 pax) | $2,200 | ₹1,82,600 |
| **Audio-Visual (AV)** | LED projector, screen, sound system, 3 mics, stage lights | $800 | ₹66,400 |
| **Branding & Decor** | Stage backdrop, 2 roll-up standees, registration desk branding, badges | $500 | ₹41,500 |
| **Speaker & VIPs** | Honorariums, mementos/gifts, and local travel transfers | $500 | ₹41,500 |
| **Marketing & Invitations** | Digital ads, email marketing platform, WhatsApp business API | $300 | ₹24,900 |
| **Stationery & Handouts** | Notepad, pens, and printed agenda booklets for 100 guests | $200 | ₹16,600 |
| **Contingency Fund** | Emergency buffer (approx. 10%) | $500 | ₹41,500 |
| **Total** | | **$5,000** | **₹4,15,000** |



### 4. Complete Checklist

*   **Pre-Event Phase:**
    *   [ ] Finalize event theme, agenda, and speaker lineup.
    *   [ ] Book venue and pay advance deposit.
    *   [ ] Design branding assets (backdrop, registration badges, social media flyers).
    *   [ ] Set up online registration and ticketing page.
    *   [ ] Procure speaker gifts and delegate kits (notebooks & pens).
*   **On-Site Setup Phase (17 Aug 2025):**
    *   [ ] Run dry run/sound check with speakers.
    *   [ ] Set up registration desk with badges sorted alphabetically.
    *   [ ] Verify stage setup, backdrop alignment, and lighting.
    *   [ ] Test internet bandwidth and live presentation slides.
*   **Post-Event Phase:**
    *   [ ] Send "Thank You" emails with presentation slides and feedback forms.
    *   [ ] Process final payments for vendors.
    *   [ ] Share post-event press release/social media highlights.



### 5. Invitation Management
*   **Platform Setup:** Use local-friendly platforms like **Townscript** or **Allevents.in** (integrated with INR payment gateway if ticketing is involved) or **RSVPify** for free events.
*   **Communication Timeline:**
    *   *First Invite (Save the Date):* 8 weeks prior (18 June 2025).
    *   *Official Invitation with Agenda:* 4 weeks prior (18 July 2025).
    *   *Reminder 1:* 2 weeks prior (4 August 2025).
    *   *Final Logistics/QR Code for Entry:* 3 days prior (15 August 2025).
*   **Local Outreach:** Leverage WhatsApp Business Broadcasts (highly effective in Hyderabad for professional turnouts) alongside professional email campaigns.



### 6. Equipment Requirements
*   **Visuals:** 
    *   1 Main LED Screen (minimum 12x8 ft) or high-lumens projector.
    *   1 Comfort monitor on floor for the speaker.
    *   1 Wireless presenter clicker.
*   **Audio:**
    *   2 Cordless hand-held microphones.
    *   2 Lapel/collar microphones for panel speakers.
    *   Podium microphone.
    *   PA Sound system suited for 100 pax.
*   **Stage & Lighting:**
    *   Standard elevated stage (8x12 ft).
    *   Warm stage lighting (avoiding glare on the screen).
    *   3 chairs and 1 coffee table for panel discussions.
*   **Power & Connectivity:**
    *   High-speed dedicated Wi-Fi (minimum 50 Mbps upload/download).
    *   Dedicated UPS/Generator backup for the stage AV.



### 7. Timeline Before Event

*   **3 Months Prior (May 2025):**
    *   Confirm core organizing team and assign roles.
    *   Shortlist and lock the Hyderabad venue.
*   **2 Months Prior (June 2025):**
    *   Invite and confirm keynote speakers.
    *   Launch registration landing page.
*   **1 Month Prior (July 2025):**
    *   Order promotional materials and delegate kits.
    *   Finalize menu with the venue catering team.
*   **2 Weeks Prior (Early August 2025):**
    *   Review RSVP counts; push targeted marketing if registrations are low.
    *   Finalize presentation slides from all speakers.
*   **1 Week Prior (Mid-August 2025):**
    *   Print badges, signages, and attendee registers.
    *   Conduct brief online orientation with volunteers/staff.



### 8. Timeline On Event Day (18 Aug 2025)

*   **07:30 AM – 08:30 AM:** Vendor arrival, AV check, and final slide loading.
*   **08:30 AM – 09:30 AM:** Registration desk opens; morning tea/coffee served.
*   **09:30 AM – 09:45 AM:** Welcome address and introductory remarks.
*   **09:45 AM – 11:00 AM:** Keynote Session 1 + Q&A.
*   **11:00 AM – 11:30 AM:** Networking High-Tea break.
*   **11:30 AM – 01:00 PM:** Panel Discussion & Interactive Q&A.
*   **01:00 PM – 02:00 PM:** Networking Buffet Lunch.
*   **02:00 PM – 03:30 PM:** Masterclass/Technical Session.
*   **03:30 PM – 04:00 PM:** Closing remarks, feedback collection, and distribution of mementos.
*   **04:00 PM onwards:** High Tea and dispersal.



### 9. Risk Management Tips
*   **Monsoon Prep (Crucial for August in Hyderabad):** August is peak monsoon season. Choose a venue with underground parking or dry drop-off zones to protect guests from sudden downpours. Have umbrellas ready at the entrance.
*   **Traffic Buffer:** Hyderabad traffic (especially near Hitec City/Madhapur) peak hours can cause delays. Schedule registration to start 1 hour before the first talk to absorb late arrivals.
*   **Power Outages:** Ensure the venue has an automatic generator switchover (DG Backup) that takes less than 10 seconds to activate.
*   **Speaker Backup:** Keep one internal/local standby speaker ready in case a flight delay prevents an outstation speaker from arriving.



### 10. Customized Recommendations
*   **Local Culinary Touch:** Enhance the menu with local Hyderabad favorites. Serve *Irani Chai* with *Osmania Biscuits* during the morning/evening tea breaks, and include a mild *Hyderabadi Veg/Chicken Biryani* in the lunch buffet.
*   **Go Green:** Instead of plastic water bottles, request the venue to provide glass bottles/dispensers. Use digital programs (QR codes on badges) instead of printing a 10-page booklet for every user.
*   **Easy Commute:** Provide clear directions to the venue detailing the nearest Hyderabad Metro Station (e.g., "5 minutes from Durgam Cheruvu Metro Station") on the digital invitation.

[ ]
