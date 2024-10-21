# MiniURL 

This document outlines the design and implementation of MiniURL, a simple URL shortening developed with Ruby on Rails 7.2.1, PostgreSQL for the database, and TailwindCSS for styling.

## Project Overview 
MiniURL is a microservice application that allows users to shorten long URLs into a user-friendly format. Its core functionalities include:
* **URL Shortening:** Users can submit a target URL and receive a unique, shortened version. 
* **Shortened URL Information Display:** After shortening, MiniURL presents the shortened URL, the original target URL, and the title tag of the target website. 
* **Public Sharing:** Generated short URLs can be shared publicly and accessed by anyone. 
* **Click Tracking:** MiniURL tracks the number of clicks, originating geolocation (city, state and country) and the timestamp for each visit to shortened URL.
* **Usage Report:** A dashboard displays the click statistics for shortened URLs.
* **User UUID with Cookies:** MiniURL utilizes cookies to store the user's UUID, enabling quick access to their generated short URLs without requiring authentication.

## Technologies used
* **Full-Stack Framework:** Ruby on Rails (v7.2.1)
* **Database:** PostgreSQL
* **Frontend Styling:** TailwindCSS, DaisyUI
* T**esting Framework:** RSpec

Additional Gems:
- **Nokogiri:** For web scraping to retrieve title tags from URLs
- **Webmock:** To mock HTTP requests during testing.
- **Dotenv:** For environment variable management. 
- **Rails Controller Testing:** Enhances testing capabilities for Rails controllers
- **Geocoder:** For geolocation lookup of clicks. 

## Short URL Path Implementation
### URI Pattern
* Short URLs in MiniURL follow this format: `https://yourdomain.com/short_url_path`, where `short_url_path` is a unique identifier created from a randomly generated alphanumeric string.
* The `generate_short_url` method uses `SecureRandom.base58(UNIQUE_ID_LENGTH)` method, which generate a random alphanumeric string of exactly 8 characters, excluding the characters 0, O, I, and l. 
```ruby
# Generating a random unique short code based on Unique Id Length
short_url_path = SecureRandom.base58(UNIQUE_ID_LENGTH)
```

### Length Limitation
The maximum length for the short URL path is 8 characters, as defined by the `UNIQUE_ID_LENGTH` constant within the Url model. This length is chosen for its efficiency in typing, reading, and remembering while ensuring uniqueness.

### Uniqueness
* Although the probability of generating an existing short URL path is extremely small (approximately 0.0000000000007808%), there is still a potential for collisions due to the random nature of the generation process. To mitigate this risk, the application implements a collision-handling mechanism.
* The generate_short_url method includes a loop that continuously generates new shortcodes until it finds one that does not already exist in the database. This ensures that every short URL is unique, even if a collision occurs during the random generation process.
```ruby
def generate_short_url
  loop do
    short_url_path = SecureRandom.base58(UNIQUE_ID_LENGTH)
    self.short_url = short_url_path
    if !Url.exists?(short_url: self.short_url)
      break
    end
  end
end
```

## Limitations
### 1. Potential for Collisions: 
* While the `generate_short_url` method utilizes random generation, there remains a possibility of collisions if two generated short URL paths are identical. The implementation checks for uniqueness but may experience performance overhead as the application scales up, especially with a large number of concurrent URL creations.

### 2. Error Handling and User Experience:
* Error handling for fetching titles from target URLs is basic. If an error occurs, the title defaults to "Unknown Title," which may not provide the best user experience.

### 3. Scalability Considerations: 
* As the application grows, performance may be impacted by the way URLs are stored and retrieved from the database. Without efficient indexing and management strategies, speed may degrade as more requests are processed.

### 4. Security Concerns:
* The application is vulnerable to various malicious attacks, including Distributed Denial of Service (DDoS) attacks, which can overwhelm the server and lead to downtime or degraded performance. Without rate limiting or throttling, the system may struggle to handle traffic surges or abuse. Additionally, allowing users to shorten arbitrary URLs exposes the service to risks such as phishing and linking to harmful content. Furthermore, cross-site scripting (XSS) attacks could occur if user input is not properly sanitized, allowing attackers to inject malicious scripts into web pages viewed by other users. Implementing strict domain validation and comprehensive input sanitization is essential to mitigate these risks.

## Workarounds
### 1. Database Tracking for Existing Short URLs:
* A robust database structure should track existing short URLs effectively. Implementing indexing on the `short_url` column will enhance lookup performance and prevent collisions.

### 2. Caching with Redis: 
* Utilize Redis for caching frequently accessed data, such as short URLs and their corresponding target URLs. This will enhance performance by reducing database load and speeding up response times for users.

### 3. Rate Limiting and Load Balancing:
* Introduce rate limiting to control the number of requests a user can make in a given timeframe, preventing abuse of the service. Additionally, implement load balancing strategies to distribute incoming requests across multiple servers, improving reliability and performance during peak usage times.

### 4. Database Sharding:
* Consider database sharding to improve scalability. By distributing data across multiple database instances, the application can handle larger volumes of requests and maintain performance levels as it scales.

## Conclusion
The MiniURL application provides users with a streamlined way to shorten URLs while tracking usage statistics and displaying them in an organized dashboard. Despite certain limitations regarding scalability and error handling, it delivers an effective and simple URL shortening solution. Future enhancements, such as caching, rate limiting, load balancing, and database sharding, will further improve functionality and user experience.