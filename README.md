# Jekyll Blog with Netlify CMS

A modern, responsive blog built with Jekyll, the Minimal Mistakes theme, and Netlify CMS for easy content management. This setup provides a perfect balance between performance, functionality, and ease of use.

## 🚀 Features

- **Jekyll Static Site Generator**: Fast, secure, and SEO-friendly
- **Minimal Mistakes Theme**: Beautiful, responsive design with modern features
- **Netlify CMS**: User-friendly web-based content management
- **Automatic Deployment**: GitHub Actions + GitHub Pages or Netlify
- **SEO Optimized**: Built-in SEO tags, sitemap, and RSS feed
- **Contact Form**: Netlify Forms integration
- **Social Sharing**: Built-in social media sharing buttons
- **Comments Ready**: Disqus integration available
- **Mobile Responsive**: Looks great on all devices
- **Custom Domain Ready**: Easy setup for your own domain

## 📋 Quick Start

### Option 1: Deploy to Netlify (Recommended)

1. **Fork this repository** to your GitHub account
2. **Connect to Netlify**:
   - Go to [Netlify](https://netlify.com)
   - Click "New site from Git"
   - Connect your GitHub account
   - Select your forked repository
   - Build settings should auto-detect (Jekyll)
3. **Enable Netlify Identity**:
   - Go to Site Settings → Identity
   - Enable Identity
   - Set registration preferences (invite only recommended)
   - Enable Git Gateway
4. **Configure your site**:
   - Update `_config.yml` with your information
   - Push changes to trigger deployment
5. **Access CMS**: Visit `yoursite.netlify.app/admin`

### Option 2: Deploy to GitHub Pages

1. **Fork this repository**
2. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Source: GitHub Actions
3. **Update configuration**:
   - Edit `_config.yml` with your GitHub Pages URL
   - Update `url` and `baseurl` settings
4. **Push changes**: GitHub Actions will automatically build and deploy

## ⚙️ Configuration

### Site Settings

Edit `_config.yml` to customize your blog:

```yaml
# Site Settings
title: "Your Blog Title"
subtitle: "Your Blog Subtitle"
description: "Your blog description"
url: "https://yourdomain.com"
baseurl: "" # Leave empty for custom domain, or "/repo-name" for GitHub Pages

# Author Information
author:
  name: "Your Name"
  bio: "Your bio"
  avatar: "/assets/images/bio-photo.jpg"
  location: "Your Location"
  email: "your.email@example.com"
```

### Social Links

Update the social links in `_config.yml`:

```yaml
author:
  links:
    - label: "Website"
      icon: "fas fa-fw fa-link"
      url: "https://your-website.com"
    - label: "Twitter"
      icon: "fab fa-fw fa-twitter-square"
      url: "https://twitter.com/yourusername"
    - label: "GitHub"
      icon: "fab fa-fw fa-github"
      url: "https://github.com/yourusername"
```

### Netlify CMS Configuration

The CMS configuration is in `admin/config.yml`. You can customize:

- Collection fields
- Media folder location
- Authentication settings
- Editorial workflow

## 📝 Content Management

### Using Netlify CMS (Web Interface)

1. Visit `yoursite.com/admin`
2. Log in with Netlify Identity
3. Create and edit posts through the interface
4. Upload images through the media library
5. Publish posts directly from the CMS

### Manual Content Creation

Create posts in the `_posts` folder with this naming convention:
`YYYY-MM-DD-post-title.md`

Example frontmatter:
```yaml
---
layout: single
title: "Your Post Title"
date: 2024-01-15 10:00:00 -0000
excerpt: "Brief description"
categories:
  - blog
tags:
  - tag1
  - tag2
header:
  overlay_image: /assets/images/your-image.jpg
  teaser: /assets/images/teaser-image.jpg
author_profile: true
read_time: true
comments: true
share: true
related: true
---

Your post content here...
```

## 🎨 Customization

### Custom CSS

Add custom styles to `assets/css/main.scss`. The file already includes:
- Contact form styling
- Enhanced readability
- Responsive improvements
- Dark mode support

### Navigation

Update the navigation menu in `_data/navigation.yml`:

```yaml
main:
  - title: "About"
    url: /about/
  - title: "Posts"
    url: /posts/
  - title: "Categories"
    url: /categories/
  - title: "Tags"
    url: /tags/
  - title: "Contact"
    url: /contact/
```

### Custom Pages

Create pages in the `_pages` folder:

```yaml
---
layout: single
title: "Page Title"
permalink: /page-url/
---

Page content here...
```

## 🔧 Local Development

### Prerequisites

- Ruby 2.5.0 or higher
- Bundler gem

### Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/your-blog-repo.git
   cd your-blog-repo
   ```

2. **Install dependencies**:
   ```bash
   bundle install
   ```

3. **Serve locally**:
   ```bash
   bundle exec jekyll serve
   ```

4. **View your site**: Open `http://localhost:4000`

### Development Commands

```bash
# Serve with drafts
bundle exec jekyll serve --drafts

# Serve with live reload
bundle exec jekyll serve --livereload

# Build for production
bundle exec jekyll build
```

## 🌐 Custom Domain Setup

### For Netlify

1. Go to Site Settings → Domain management
2. Add your custom domain
3. Configure DNS with your domain provider
4. Update `_config.yml` with your domain

### For GitHub Pages

1. Add a `CNAME` file with your domain
2. Configure DNS with your domain provider
3. Update `_config.yml` with your domain
4. Enable HTTPS in repository settings

## 📧 Contact Form Setup

The contact form uses Netlify Forms:

1. **Deploy to Netlify** (required for forms)
2. **Form submissions** appear in your Netlify dashboard
3. **Email notifications** can be configured in site settings
4. **Spam protection** is built-in with honeypot field

## 💬 Comments Setup (Optional)

To enable Disqus comments:

1. **Create a Disqus account**
2. **Add your shortname to `_config.yml`**:
   ```yaml
   comments:
     provider: "disqus"
     disqus:
       shortname: "your-disqus-shortname"
   ```

## 📊 Analytics Setup (Optional)

To add Google Analytics:

```yaml
analytics:
  provider: "google-gtag"
  google:
    tracking_id: "G-XXXXXXXXXX"
```

## 🔒 Security

The setup includes several security features:
- Content Security Policy headers
- XSS protection
- Frame options
- HTTPS enforcement
- Secure form handling

## 📱 PWA Features (Optional)

To make your blog a Progressive Web App:
1. Add a `manifest.json` file
2. Include a service worker
3. Add offline capabilities

## 🚀 Performance Optimization

The blog is optimized for performance with:
- Static site generation
- Image optimization
- CSS/JS minification
- CDN delivery (via hosting platform)
- Caching headers

## 🛠️ Troubleshooting

### Common Issues

**Build fails**:
- Check Ruby version compatibility
- Verify Gemfile.lock is updated
- Check for YAML syntax errors in frontmatter

**Netlify CMS login issues**:
- Verify Identity is enabled
- Check Git Gateway configuration
- Ensure admin files are properly deployed

**Images not displaying**:
- Check file paths in frontmatter
- Verify images are in the correct directory
- Check image file permissions

**Custom domain not working**:
- Verify DNS configuration
- Check CNAME file (GitHub Pages)
- Wait for DNS propagation (24-48 hours)

### Getting Help

- Check [Jekyll documentation](https://jekyllrb.com/docs/)
- Review [Minimal Mistakes docs](https://mmistakes.github.io/minimal-mistakes/)
- Visit [Netlify CMS docs](https://www.netlifycms.org/docs/)
- Search [GitHub issues](https://github.com/mmistakes/minimal-mistakes/issues)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

## 🎯 Next Steps

After deployment, consider:

1. **SEO optimization**: Submit sitemap to search engines
2. **Content planning**: Develop an editorial calendar
3. **Social media**: Set up automated social sharing
4. **Newsletter**: Add email subscription with Mailchimp/ConvertKit
5. **Monitoring**: Set up Google Analytics and Search Console
6. **Backup**: Regular backups (Git provides version control)

## 📧 Support

Need help? Create an issue in this repository or contact [your.email@example.com](mailto:your.email@example.com).

---

**Happy blogging!** 🎉