# Project 2 Proposal: Facebook Image Analysis Web App 

## Group Name: Group9

## Group Members:
Siddhesh Kisan More(su4822)
Atharva Ashok Jadhav(hz6667)
Vedashree Vilas Bhat(dl4176)

# Application Purpose 
Our web application, "FaceInsight," is designed to analyze Facebook user photos using the Google Vision API. The purpose of this app is to provide users with insights and patterns from their photo collection, including emotional analysis, object detection, and image categorization. Users will be able to log in with their Facebook credentials, upload their photos, and see meaningful results derived from advanced image processing. 

# Unique Feature/Objective 
* The non-trivial aspect of "FaceInsight" is that it not only performs basic image processing but also provides an emotional and situational summary of users' photo histories. By leveraging the Google Vision API, the app will: 

* Detect faces and analyze emotional states (happy, sad, angry, etc.) across multiple photos. 

* Categorize images based on detected objects (e.g., pets, buildings, nature). 

* Provide an overall "Photo Sentiment Report" that summarizes the user's mood in their photos across different time periods or events. 

* Allow users to create photo albums based on detected patterns (e.g., all photos with pets, all vacation photos, etc.). 

# Enhanced AI-Generated Album Titles & Summaries
Integrating NLP (Natural Language Processing) with a customizable album title and summary generator, FaceInsight aims to provide users with a unique and contextually enriched experience by using emotional, contextual, and personal data. Customization options allow users to define themes, specify moods, and choose stylistic preferences for album titles, giving users more control over how their memories are presented.

Personalized Title Styles and Themes:

Thematic Title Suggestions: Users can select from title themes like "Family Moments," "Travel Diaries," or "Life’s Little Moments."
Custom Mood Themes: Users can choose mood-specific titles, such as "Peaceful Days" or "Exciting Escapes," to match the overall sentiment detected across photos.
Seasonal & Location-Based Titles: AI will suggest titles based on season or location, such as "Autumn Adventures in the City" or "Winter Getaway Memories."
Dynamic Summaries Based on Event Type:

Event Identification: For photos with location tags and event indicators (e.g., holiday weekends, festivals), AI generates titles like "Fourth of July BBQ" or "Thanksgiving Family Time."
Customizable Length: Users can choose between brief summaries (one line) or more detailed summaries that highlight key emotions, activities, and objects detected in the photos.
Sentiment-Driven Customization:

Mood Keywords: Users can select specific moods to emphasize in titles and summaries, such as "Joyful," "Reflective," or "Surprising."
Emotion Highlights: AI will automatically detect and highlight dominant emotions in a group of photos, providing titles like "Happy Days with Friends" or "Serene Nature Escapes."

# Interface Mockup 
## Login Screen:
* Facebook Login: Users can log in via Facebook authentication to retrieve their photo albums. 

![](https://github.com/siddheshmore12/Project2/blob/main/Login.png)

## Main Dashboard:
* Upload/Select Photos: After login, users can select specific photo albums for analysis. 

* Analysis Results: The interface will display a summary of the analyzed data: 

       Emotional analysis (e.g., "50% of photos show happy faces"). 

       Object detection (e.g., "10 images contain pets, 5 contain cars"). 

       Sentiment summary and potential categorization into "events" (e.g., "Holiday 2022", "Pets Album"). 

       Users can download a PDF report of their photo insights. 

![](https://github.com/siddheshmore12/Project2/blob/main/Dashboard.png)

# How the Google Vision API and Database Are Used 
* Google Vision API Integration: 

After selecting photos, our app will send each image to the Google Vision API for analysis. The API will return data such as facial emotion recognition, object detection, and image labels. 

* Storage in Google Cloud Database (Firestore): 

The analyzed data (emotional states, detected objects, and tags) will be stored in a Firestore database, enabling users to view their past analyses whenever they log back in. 

Each user’s data will be linked to their unique Facebook ID, ensuring secure and personal storage of analysis results. 

# Output 

1. Emotional Summary: The app will display a breakdown of detected emotions across a user’s photo albums (e.g., happiness, surprise, etc.). 

1. Categorized Photo Albums: Users can view their photos categorized by detected objects or events, such as "Vacation Photos" or "Photos with Pets." 

1. Sentiment Report: Users will be able to download a summary of their photo sentiments and object detections in a report format (PDF/CSV). 

1. Interactive Dashboard: The results will be presented interactively, allowing users to click on each detected category or emotion to filter and view relevant photos. 

# Cloud Deployment 
Our app will be deployed using Google Cloud Run as the Platform as a Service (PaaS) to ensure scalability and easy access. The application will be hosted on a dynamic URL, allowing users to log in, analyze photos, and view their results from any device. 

# Conclusion 
"FaceInsight" provides a unique, non-trivial application of the Google Vision API by offering users a deep dive into the emotional and situational aspects of their photos. With Facebook login integration, Google Vision’s powerful analysis, and seamless cloud deployment, our app aims to deliver a creative, fun, and insightful experience for users looking to explore their digital memories