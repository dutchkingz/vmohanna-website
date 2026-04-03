# Personal CV Website (Ruby on Rails)

We will pivot our approach and build your personal CV website using **Ruby on Rails**. Rails provides an excellent structured foundation, and we will pair it with custom, high-end vanilla CSS and JavaScript to ensure the visuals are absolutely stunning and modern.

## Proposed Changes

We will generate a new Rails application directly in the `vmohanna` repository.

### Phase 1: Rails Initialization
- Run `rails new . -d sqlite3` (or an equivalent minimal setup tailored for a CV site).
- Create a `Pages` controller with a `home` action.
- Configure `config/routes.rb` to set `root 'pages#home'`.

### Phase 2: Views & Assets
- **HTML Structure:** We'll build `app/views/pages/home.html.erb` with semantic sections for your Hero, Experience, Education, Skills, and Contact.
- **Styling:** We will create `app/assets/stylesheets/custom_theme.css` to build an ultra-premium, modern dark-mode design (incorporating deep colors, glassmorphism, and neon/gradient accents).
- **Interactivity:** We will add vanilla JavaScript in `app/javascript/` or `app/assets/javascripts/` to handle smooth scrolling, hover micro-animations, and scroll-fade entries.

### Phase 3: CV Data Integration
- Below is a section for you to paste your CV!

---

# PASTE YOUR CV HERE
Please replace this text with the contents of your CV, or describe the experience and skills you would like to showcase.

(e.g., Summary, Experience, Education, Skills)
