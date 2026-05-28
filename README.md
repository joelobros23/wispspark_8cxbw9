# WispSpark - LA4YPH2

![WispSpark Logo Placeholder](https://via.placeholder.com/150x50?text=WispSpark)

## Discover, Connect, and Illuminate Your Digital Niche

WispSpark - LA4YPH2 is a pioneering Ruby on Rails application designed to be the definitive platform for discovering, connecting with, and fostering niche online communities, resource groups, and knowledge hubs. In an increasingly vast digital landscape, finding your specific tribe or the precise information you need can feel like searching for a spark in the dark. WispSpark illuminates these hidden corners, bringing together individuals with highly specialized interests, unique passions, and shared curiosities.

Our mission is to cultivate a vibrant ecosystem where obscure hobbies, academic pursuits, professional development groups, and creative collaborations can thrive beyond the noise of mainstream social media. WispSpark provides the tools for both community leaders to establish and manage their specialized enclaves, and for users to seamlessly navigate this rich tapestry of unique digital spaces.

This repository, identified as LA4YPH2, represents the core codebase for the WispSpark platform, focusing on robust backend architecture, intuitive user experience, and scalable performance to serve a global community of diverse interests.

---

### Table of Contents

1.  [About the Project](#about-the-project)
    *   [Vision and Mission](#vision-and-mission)
    *   [Problem Solved](#problem-solved)
    *   [Target Audience](#target-audience)
    *   [Technological Edge](#technological-edge)
2.  [Key Features](#key-features)
    *   [User Authentication & Profile Management](#user-authentication--profile-management)
    *   [Community Creation & Moderation](#community-creation--moderation)
    *   [Advanced Search & Discovery Engine](#advanced-search--discovery-engine)
    *   [Rich Content Management](#rich-content-management)
    *   [Interactive Discussion Forums](#interactive-discussion-forums)
    *   [Real-time Notifications](#real-time-notifications)
    *   [Resource Library & File Sharing](#resource-library--file-sharing)
    *   [Reputation & Gamification System](#reputation--gamification-system)
    *   [API Integration Capabilities](#api-integration-capabilities)
3.  [Screenshots / Demo](#screenshots--demo)
4.  [Technology Stack](#technology-stack)
5.  [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation](#installation)
    *   [Database Setup](#database-setup)
    *   [Running the Application](#running-the-application)
    *   [Running Tests](#running-tests)
6.  [Configuration](#configuration)
    *   [Environment Variables](#environment-variables)
    *   [Email Settings](#email-settings)
7.  [Usage](#usage)
    *   [Creating a New Account](#creating-a-new-account)
    *   [Discovering Communities](#discovering-communities)
    *   [Joining and Participating](#joining-and-participating)
    *   [Creating Your Own Community](#creating-your-own-community)
8.  [Roadmap](#roadmap)
9.  [Contributing](#contributing)
    *   [How to Contribute](#how-to-contribute)
    *   [Reporting Bugs & Suggesting Features](#reporting-bugs--suggesting-features)
    *   [Code Style Guide](#code-style-guide)
    *   [Commit Message Guidelines](#commit-message-guidelines)
    *   [Security Vulnerabilities](#security-vulnerabilities)
    *   [Contributor Covenant Code of Conduct](#contributor-covenant-code-of-conduct)
10. [License](#license)
11. [Contact](#contact)
12. [Acknowledgements](#acknowledgements)

---

### About the Project

#### Vision and Mission

Our vision for WispSpark is to become the trusted digital commons for specialized knowledge and community building. We aim to empower individuals to find their intellectual and creative counterparts, fostering deep connections and collaborative opportunities that might otherwise remain undiscovered. Our mission is to build a robust, intuitive, and secure platform that prioritizes user experience, data privacy, and the integrity of specialized discussions. We believe in the power of niche communities to drive innovation, preserve unique skills, and enrich lives.

#### Problem Solved

In today's digital landscape, finding high-quality, focused communities around specialized interests is challenging. Mainstream platforms often suffer from:
*   **Information Overload:** Niche content gets buried under a deluge of general posts.
*   **Algorithmic Bias:** Discovery is often dictated by broad popularity rather than specific relevance.
*   **Lack of Moderation Tools:** General platforms struggle to provide specialized tools for community leaders to maintain focused discussions.
*   **Privacy Concerns:** Users are hesitant to engage in deep discussions on platforms with opaque data practices.
*   **Monetization Pressures:** Ad-driven models often compromise user experience and content quality.

WispSpark addresses these issues by offering a dedicated space where precision discovery, thoughtful engagement, and community-led moderation are paramount.

#### Target Audience

WispSpark is designed for:
*   **Specialized Enthusiasts:** Individuals passionate about niche hobbies, obscure topics, or unique crafts.
*   **Academic Researchers:** Scholars looking for dedicated forums to discuss specific methodologies, theories, or findings.
*   **Professional Development Groups:** Industry-specific collectives seeking to share knowledge, best practices, and career advice.
*   **Creative Collaborators:** Artists, writers, developers, and designers seeking peers for feedback, joint projects, or inspiration.
*   **Educators and Learners:** Those seeking or offering deep dives into particular subjects beyond formal education.
*   **Community Leaders:** Individuals eager to cultivate and moderate focused online groups with tailored tools.

#### Technological Edge

Built on Ruby on Rails, WispSpark leverages the framework's convention-over-configuration philosophy to ensure rapid development, maintainability, and a robust architecture. Rails' commitment to developer happiness allows us to focus on delivering rich features and a seamless user experience, while benefiting from a mature ecosystem of gems and best practices for security and performance.

---

### Key Features

WispSpark provides a comprehensive suite of features designed to facilitate discovery, engagement, and management of specialized online communities.

#### User Authentication & Profile Management
*   **Secure Registration & Login:** Robust Devise-based authentication with email confirmation, password recovery, and multi-factor authentication (MFA) options.
*   **Customizable User Profiles:** Personalize your public profile with interests, skills, bio, and links to external portfolios/profiles.
*   **Privacy Settings:** Granular control over profile visibility, notification preferences, and data sharing.
*   **Activity Feed:** A personalized feed showcasing activities from communities you've joined and users you follow.

#### Community Creation & Moderation
*   **Intuitive Community Setup:** Guided workflow for creating new communities, defining their purpose, rules, and privacy settings (public, private, invite-only).
*   **Dedicated Moderation Dashboard:** Tools for community owners and appointed moderators to approve/reject posts, manage members, enforce rules, and handle reports.
*   **Customizable Roles & Permissions:** Assign various roles within a community (e.g., Administrator, Moderator, Contributor, Member) with distinct access levels.
*   **Community Guidelines:** Easily define and display specific rules for each community, fostering a respectful environment.

#### Advanced Search & Discovery Engine
*   **Semantic Search:** Powerful search capabilities allowing users to find communities, posts, and resources based on keywords, tags, categories, and even content similarity.
*   **Categorization & Tagging System:** Hierarchical categories and user-defined tags for precise organization and discovery of communities and content.
*   **Discovery Algorithms:** Intelligent algorithms suggest relevant communities and content based on user interests, activity, and profile data, while still prioritizing user choice.
*   **Trending & Featured Communities:** Highlight new, active, or particularly insightful communities.

#### Rich Content Management
*   **Markdown Support:** Rich text editor with full Markdown support for posts, comments, and community descriptions, allowing for code blocks, images, and formatted text.
*   **Embedded Media:** Seamlessly embed videos, audio, and other external media from popular services.
*   **Drafts & Versioning:** Save content as drafts and track revisions for collaborative or complex posts.
*   **Pinning & Announcement Features:** Community moderators can pin important posts or make site-wide announcements.

#### Interactive Discussion Forums
*   **Threaded Discussions:** Classic forum-style discussions with nested replies, making conversations easy to follow.
*   **Polls & Surveys:** Create interactive polls and surveys within communities to gather opinions and insights.
*   **Reactions & Upvoting:** Engage with content using emoji reactions and a fair upvoting/downvoting system to highlight valuable contributions.
*   **Direct & Group Messaging:** Private messaging features for one-on-one communication and small group collaborations.

#### Real-time Notifications
*   **Browser & Email Notifications:** Configurable notifications for new posts, replies, mentions, community announcements, and direct messages.
*   **In-app Notification Center:** A dedicated hub to view and manage all your WispSpark notifications.

#### Resource Library & File Sharing
*   **Organized File Storage:** Upload and manage files (documents, images, PDFs) within communities, creating a centralized resource library.
*   **Version Control for Resources:** Track changes and access previous versions of shared files.
*   **Link Aggregation:** Curate and share external links relevant to the community's focus.

#### Reputation & Gamification System
*   **Contribution Badges:** Earn badges for significant contributions, active participation, or community moderation.
*   **Reputation Points:** A transparent system rewarding valuable interactions, quality content, and helpfulness, visible on user profiles.
*   **Leaderboards:** Showcase top contributors within communities or across the platform.

#### API Integration Capabilities
*   **RESTful API (Planned):** A robust API to allow external applications to interact with WispSpark data and features (e.g., custom dashboards, mobile app integrations).

---

### Screenshots / Demo

*(Placeholder for future content. Once deployed, this section will include screenshots and/or a link to a live demo.)*

*   **Homepage:** [Screenshot of Homepage]
*   **Community Page:** [Screenshot of a Community's main page]
*   **Post Editor:** [Screenshot of the rich text editor]
*   **User Profile:** [Screenshot of a user's customizable profile]
*   **Live Demo:** [Link to WispSpark - LA4YPH2 instance]

---

### Technology Stack

WispSpark - LA4YPH2 is built using a modern, scalable, and maintainable technology stack:

*   **Backend:**
    *   **Ruby:** `3.2.2`
    *   **Ruby on Rails:** `7.1.3`
    *   **Database:** `PostgreSQL` (for robust relational data management)
    *   **Background Jobs:** `Sidekiq` (for asynchronous processing like email sending, image processing, notifications)
    *   **Caching:** `Redis` (for Sidekiq and general application caching)
    *   **File Storage:** `Active Storage` (with support for local, AWS S3, or Google Cloud Storage)
    *   **Authentication:** `Devise` (for robust user management)
    *   **Authorization:** `Pundit` (for granular access control)
    *   **Search:** `PgSearch` (for full-text search capabilities, leveraging PostgreSQL features)
    *   **Testing:** `RSpec` (for unit, integration, and feature tests), `Capybara` (for end-to-end testing), `FactoryBot` (for test data generation)
    *   **Code Quality:** `RuboCop` (for Ruby style enforcement)

*   **Frontend:**
    *   **HTML:** Semantic HTML5
    *   **CSS Framework:** `Tailwind CSS` (for utility-first styling and rapid UI development)
    *   **JavaScript:** `Stimulus.js` (for light-weight, declarative JavaScript) and `Turbo` (for fast page navigation) - part of the Hotwire stack.
    *   **Rich Text Editor:** `Trix` (integrated with ActionText for rich content editing)
    *   **Package Manager:** `Yarn` or `npm` (for managing frontend dependencies)

*   **Deployment & Infrastructure:**
    *   **Containerization:** `Docker` (for consistent development and deployment environments)
    *   **Web Server:** `Puma`
    *   **Reverse Proxy:** `Nginx` (in production)
    *   **Cloud Hosting:** Designed for deployment on platforms like `Heroku`, `AWS`, or `DigitalOcean`.
    *   **Monitoring:** Integrated with standard Rails logging and compatible with external monitoring tools.

---

### Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

#### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Ruby:** Version `3.2.2` or higher.
    *   We recommend using a Ruby version manager like `rbenv` or `RVM`.
    *   `rbenv install 3.2.2`
    *   `rbenv global 3.2.2`
*   **Rails:** Version `7.1.3` or higher.
    *   `gem install rails -v 7.1.3`
*   **PostgreSQL:** Version `14` or higher.
    *   [Installation Guide for PostgreSQL](https://www.postgresql.org/download/)
    *   Ensure your `postgres` user has appropriate permissions or create a new user for development.
*   **Node.js:** Version `18` or higher.
    *   [Installation Guide for Node.js](https://nodejs.org/en/download/)
*   **Yarn (or npm):**
    *   `npm install --global yarn` (if you prefer Yarn)
*   **ImageMagick:** Required for Active Storage image processing.
    *   On macOS: `brew install imagemagick`
    *   On Ubuntu/Debian: `sudo apt-get install imagemagick`

#### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-organization/wispspark-la4yph2.git
    cd wispspark-la4yph2
    ```

2.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```

3.  **Install JavaScript Dependencies:**
    ```bash
    yarn install
    # or npm install
    ```

#### Database Setup

1.  **Create the database:**
    ```bash
    rails db:create
    ```
    *   *Troubleshooting:* If you encounter issues, ensure your `config/database.yml` is correctly configured for your local PostgreSQL setup, especially username and password.

2.  **Run migrations:**
    ```bash
    rails db:migrate
    ```

3.  **Seed the database (optional):**
    ```bash
    rails db:seed
    ```
    *   This will populate your database with some initial data (e.g., admin user, sample communities, initial content) for easier development. Check `db/seeds.rb` for details.

#### Running the Application

1.  **Start the Rails server:**
    ```bash
    rails s
    ```

2.  **Start the Sidekiq worker (in a separate terminal):**
    ```bash
    bundle exec sidekiq
    ```
    *   This is crucial for processing background jobs like email notifications.

3.  **Access the application:**
    Open your web browser and navigate to `http://localhost:3000`.

#### Running Tests

To ensure everything is functioning correctly and before making any contributions, run the test suite:

```bash
bundle exec rspec
```

---

### Configuration

#### Environment Variables

WispSpark uses environment variables for sensitive data and configuration that may change between environments (development, test, production). These are managed using the `dotenv-rails` gem for local development.

1.  **Create a `.env` file:**
    Copy the `.env.example` file to `.env` in the root of the project:
    ```bash
    cp .env.example .env
    ```

2.  **Edit `.env`:**
    Open the newly created `.env` file and fill in the values for the following (minimum requirements):
    *   `DATABASE_URL`: (Usually defaults to `postgresql://localhost/wispspark_development` after `db:create` if no custom user/pass).
    *   `SECRET_KEY_BASE`: Generated automatically by Rails for new projects. You can generate a new one with `rails secret`.
    *   `REDIS_URL`: `redis://localhost:6379/1` (default for local Redis).
    *   `MAILER_SENDER_EMAIL`: The email address from which automated emails will be sent (e.g., `noreply@wispspark.com`).
    *   `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET` (if using S3 for Active Storage in development/test).
    *   ... (Other API keys or credentials as needed for specific features, e.g., external search services, payment gateways if integrated later).

    **Important:** Do **NOT** commit your `.env` file to version control. It's already in `.gitignore`.

#### Email Settings

Email delivery (e.g., for user confirmations, password resets, notifications) is configured in `config/environments/*.rb`. For development, it often uses `MailCatcher` or `letter_opener_web`. For production, you'll typically configure an SMTP server (e.g., SendGrid, Mailgun, AWS SES).

*   **Development with MailCatcher:**
    1.  Install MailCatcher: `gem install mailcatcher`
    2.  Start MailCatcher: `mailcatcher`
    3.  Emails sent by your app will appear at `http://localhost:1080`.
    4.  Ensure `config/environments/development.rb` is set to use `localhost:1025` for SMTP.

*   **Production:**
    *   Configure `config/environments/production.rb` with your chosen SMTP provider's credentials using environment variables (e.g., `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_DOMAIN`, `SMTP_ADDRESS`).

---

### Usage

Here's a brief guide on how to interact with the WispSpark platform once it's up and running:

#### Creating a New Account

1.  Navigate to `http://localhost:3000`.
2.  Click on "Sign Up" or "Register".
3.  Fill in your desired username, email, and password.
4.  Confirm your email address by clicking the link sent to your inbox (check MailCatcher if in development).
5.  Once confirmed, log in.

#### Discovering Communities

1.  From the dashboard, use the "Explore Communities" link in the navigation.
2.  Utilize the search bar to find communities by keywords (e.g., "AI Ethics," "Vintage Camera Repair," "Indie Game Dev").
3.  Browse through categories or trending lists to find interesting groups.
4.  Click on a community to view its description, rules, and public activity.

#### Joining and Participating

1.  For public communities, simply click the "Join Community" button.
2.  For private or invite-only communities, you may need to request access or receive an invitation.
3.  Once a member, you can:
    *   Create new posts or topics.
    *   Reply to existing discussions.
    *   Upvote/react to content.
    *   Share resources in the community's library.

#### Creating Your Own Community

1.  Ensure you are logged in.
2.  Look for a "Create New Community" button or link on your dashboard or the explore page.
3.  Follow the guided steps:
    *   **Name & Description:** Give your community a clear name and a detailed description of its purpose.
    *   **Categories & Tags:** Assign relevant categories and tags for discoverability.
    *   **Privacy Settings:** Choose whether it's public, private, or invite-only.
    *   **Rules:** Define clear guidelines for members.
4.  Once created, you'll be the community owner with full moderation privileges. Start inviting members and posting content!

---

### Roadmap

WispSpark is continuously evolving. Here are some key features and enhancements planned for future iterations:

*   **Phase 1: Core Platform (Current - LA4YPH2)**
    *   User authentication & profile management.
    *   Community creation, basic moderation, and membership.
    *   Discussion forums (posts, comments, replies).
    *   Basic search and categorization.
    *   Real-time notifications.
    *   File uploads (Active Storage).

*   **Phase 2: Enhanced Engagement & Discovery**
    *   Advanced semantic search and personalized recommendations.
    *   Private messaging and group chats within communities.
    *   Events calendar for communities.
    *   Live discussion threads (e.g., for Q&A sessions or AMAs).
    *   User reputation and badging system.
    *   Community analytics for moderators.

*   **Phase 3: Ecosystem Expansion & Monetization (Future Consideration)**
    *   Full RESTful API for third-party integrations.
    *   Mobile application (iOS/Android).
    *   Premium community features (e.g., enhanced storage, dedicated support).
    *   Subscription-based model for community creators (optional).
    *   Integration with external collaboration tools (e.g., Discord, Slack, GitHub).

*   **Ongoing Initiatives:**
    *   Continuous security audits and performance optimizations.
    *   User feedback integration and UI/UX refinements.
    *   Scalability improvements for growing user base.
    *   Accessibility enhancements.

---

### Contributing

We welcome contributions from the community to make WispSpark even better! Whether it's reporting a bug, suggesting a new feature, or submitting code, your help is invaluable.

#### How to Contribute

1.  **Fork the repository:**
    Go to the WispSpark - LA4YPH2 GitHub repository and click the "Fork" button.

2.  **Clone your fork:**
    ```bash
    git clone https://github.com/your-username/wispspark-la4yph2.git
    cd wispspark-la4yph2
    ```

3.  **Create a new branch:**
    For each bug fix or feature, create a new descriptive branch:
    ```bash
    git checkout -b feature/your-awesome-feature
    # or
    git checkout -b bugfix/fix-user-login
    ```

4.  **Make your changes:**
    Implement your feature or bug fix.

5.  **Write tests:**
    Ensure your changes are covered by appropriate tests (unit, integration, feature).
    ```bash
    bundle exec rspec
    ```
    All tests must pass.

6.  **Run code quality checks:**
    Ensure your code adheres to our style guide.
    ```bash
    bundle exec rubocop -a
    ```

7.  **Commit your changes:**
    Follow the [Commit Message Guidelines](#commit-message-guidelines).
    ```bash
    git add .
    git commit -m "feat: Add user profile editing"
    ```

8.  **Push to your fork:**
    ```bash
    git push origin feature/your-awesome-feature
    ```

9.  **Create a Pull Request (PR):**
    *   Go to the original WispSpark - LA4YPH2 repository on GitHub.
    *   You should see a prompt to create a new Pull Request from your branch.
    *   Provide a clear and detailed description of your changes in the PR description template.
    *   Reference any related issues (e.g., `Closes #123`).

We will review your PR, provide feedback, and merge it if it aligns with the project's goals and standards.

#### Reporting Bugs & Suggesting Features

*   **Bugs:** If you find a bug, please open an issue on the [GitHub Issues page](https://github.com/your-organization/wispspark-la4yph2/issues). Provide a clear title, detailed steps to reproduce, expected behavior, and actual behavior. Include screenshots or error messages if possible.
*   **Feature Requests:** If you have an idea for a new feature or improvement, please open an issue with the label `enhancement`. Describe the feature, its potential benefits, and how it would ideally work.

#### Code Style Guide

*   We adhere to the [Ruby Style Guide](https://rubystyle.guide/) and enforce it using `RuboCop`. Please run `bundle exec rubocop -a` before committing to auto-correct most style issues.
*   For JavaScript, we generally follow standard ES6 practices and use `Prettier` (if integrated) for formatting.
*   Keep your code clean, readable, and well-commented where necessary.

#### Commit Message Guidelines

We follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification for commit messages. This helps us maintain a clear history and automate changelog generation.

*   **Format:** `<type>(<scope>): <description>`
*   **Example:**
    ```
    feat(communities): Add public/private community settings
    fix(auth): Resolve password reset link expiration bug
    docs(README): Update installation instructions
    refactor(users): Extract user profile logic into service object
    test(posts): Add unit tests for content validation
    chore(deps): Update Rails to 7.1.3
    ```
*   **Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
*   **Scope:** Optional, specifies the part of the codebase affected (e.g., `auth`, `communities`, `notifications`, `api`).
*   **Description:** A concise description of the change.

#### Security Vulnerabilities

If you discover a security vulnerability within WispSpark, please **DO NOT** open a public issue. Instead, please report it confidentially to [security@wispspark.com](mailto:security@wispspark.com). We will address it promptly.

#### Contributor Covenant Code of Conduct

To ensure a welcoming and inclusive environment for everyone, WispSpark adheres to the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/0/code_of_conduct.html). By participating, you are expected to uphold this code.

---

### License

The WispSpark - LA4YPH2 project is open-source and released under the [MIT License](LICENSE). You are free to use, modify, and distribute the code, provided you adhere to the terms of the license.

```
MIT License

Copyright (c) 2024 WispSpark Team

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

### Contact

For general inquiries, collaboration opportunities, or support regarding WispSpark, please reach out to:

*   **Project Maintainer:** WispSpark Team
*   **Email:** info@wispspark.com
*   **GitHub Issues:** [https://github.com/your-organization/wispspark-la4yph2/issues](https://github.com/your-organization/wispspark-la4yph2/issues)
*   **Website:** [https://www.wispspark.com](https://www.wispspark.com) (Coming Soon!)

---

### Acknowledgements

We extend our sincere gratitude to:

*   **The Ruby on Rails Core Team:** For creating and maintaining such a powerful and elegant framework.
*   **The Open Source Community:** For the countless gems, libraries, and tools that make projects like WispSpark possible.
*   **Our Early Contributors & Beta Testers:** Your feedback and dedication are invaluable.
*   **Our Mentors and Supporters:** For guiding us through the development journey.

*(Replace `your-organization` with the actual GitHub organization or username once decided. Add actual URLs for website, contact, etc. when available.)*