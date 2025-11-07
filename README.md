# Modern Blog Website

A complete, modern blog website built with Next.js 14, Tailwind CSS, and Sanity CMS. Features a responsive design, dark mode, search functionality, and comprehensive content management.

## Features

- 🏠 **Homepage** with featured posts and recent articles
- 📄 **Single Post Pages** with rich content and comments
- 🏷️ **Categories & Tags** system for content organization
- 🔍 **Search Functionality** across all posts
- 🌙 **Dark Mode** toggle
- 📱 **Responsive Design** for all devices
- ⚡ **Fast Performance** with Next.js optimizations
- 🔍 **SEO Optimized** with meta tags, sitemap, and RSS feed
- 🛠️ **Admin Dashboard** for content management
- 💬 **Comment System** for user engagement

## Tech Stack

- **Framework:** Next.js 14 with App Router
- **Styling:** Tailwind CSS
- **CMS:** Sanity.io
- **Icons:** Lucide React
- **Deployment:** Vercel (recommended)

## Getting Started

### 1. Clone and Install

```bash
git clone <your-repo-url>
cd blog-website
npm install
```

### 2. Set up Sanity CMS

1. Create a new Sanity project at [sanity.io](https://sanity.io)
2. Copy your project ID and dataset name
3. Create the following environment variables in `.env.local`:

```env
NEXT_PUBLIC_SANITY_PROJECT_ID=your_project_id_here
NEXT_PUBLIC_SANITY_DATASET=production
SANITY_AUTH_TOKEN=your_auth_token_here
NEXT_PUBLIC_SITE_URL=https://your-domain.com
```

### 3. Create Sanity Schema

Create a new file `sanity.config.ts` in your Sanity project with the following schema:

```typescript
import { defineConfig } from 'sanity'
import { deskTool } from 'sanity/desk'
import { schemaTypes } from './schemas'

export default defineConfig({
  name: 'blog',
  title: 'Modern Blog',
  projectId: 'your_project_id',
  dataset: 'production',
  plugins: [deskTool()],
  schema: {
    types: schemaTypes,
  },
})
```

Create a `schemas/index.ts` file with:

```typescript
import post from './post'
import category from './category'
import tag from './tag'
import comment from './comment'
import author from './author'

export const schemaTypes = [post, category, tag, comment, author]
```

### 4. Schema Files

Create the following schema files in a `schemas` directory:

**schemas/post.ts:**
```typescript
export default {
  name: 'post',
  type: 'document',
  title: 'Post',
  fields: [
    {
      name: 'title',
      type: 'string',
      title: 'Title',
      validation: Rule => Rule.required()
    },
    {
      name: 'slug',
      type: 'slug',
      title: 'Slug',
      options: {
        source: 'title',
        maxLength: 96
      },
      validation: Rule => Rule.required()
    },
    {
      name: 'excerpt',
      type: 'text',
      title: 'Excerpt',
      rows: 3
    },
    {
      name: 'content',
      type: 'array',
      title: 'Content',
      of: [
        {
          type: 'block'
        },
        {
          type: 'image',
          fields: [
            {
              type: 'text',
              name: 'alt',
              title: 'Alt'
            }
          ]
        }
      ]
    },
    {
      name: 'mainImage',
      type: 'image',
      title: 'Main Image',
      options: {
        hotspot: true
      }
    },
    {
      name: 'publishedAt',
      type: 'datetime',
      title: 'Published At',
      validation: Rule => Rule.required()
    },
    {
      name: 'author',
      type: 'reference',
      title: 'Author',
      to: [{ type: 'author' }],
      validation: Rule => Rule.required()
    },
    {
      name: 'categories',
      type: 'array',
      title: 'Categories',
      of: [{ type: 'reference', to: { type: 'category' } }]
    },
    {
      name: 'tags',
      type: 'array',
      title: 'Tags',
      of: [{ type: 'reference', to: { type: 'tag' } }]
    },
    {
      name: 'readingTime',
      type: 'number',
      title: 'Reading Time (minutes)'
    }
  ]
}
```

**schemas/category.ts:**
```typescript
export default {
  name: 'category',
  type: 'document',
  title: 'Category',
  fields: [
    {
      name: 'title',
      type: 'string',
      title: 'Title',
      validation: Rule => Rule.required()
    },
    {
      name: 'slug',
      type: 'slug',
      title: 'Slug',
      options: {
        source: 'title',
        maxLength: 96
      },
      validation: Rule => Rule.required()
    },
    {
      name: 'description',
      type: 'text',
      title: 'Description',
      rows: 3
    }
  ]
}
```

**schemas/tag.ts:**
```typescript
export default {
  name: 'tag',
  type: 'document',
  title: 'Tag',
  fields: [
    {
      name: 'title',
      type: 'string',
      title: 'Title',
      validation: Rule => Rule.required()
    },
    {
      name: 'slug',
      type: 'slug',
      title: 'Slug',
      options: {
        source: 'title',
        maxLength: 96
      },
      validation: Rule => Rule.required()
    }
  ]
}
```

**schemas/comment.ts:**
```typescript
export default {
  name: 'comment',
  type: 'document',
  title: 'Comment',
  fields: [
    {
      name: 'name',
      type: 'string',
      title: 'Name',
      validation: Rule => Rule.required()
    },
    {
      name: 'email',
      type: 'string',
      title: 'Email',
      validation: Rule => Rule.email()
    },
    {
      name: 'comment',
      type: 'text',
      title: 'Comment',
      validation: Rule => Rule.required()
    },
    {
      name: 'publishedAt',
      type: 'datetime',
      title: 'Published At',
      initialValue: () => new Date().toISOString()
    },
    {
      name: 'post',
      type: 'reference',
      title: 'Post',
      to: [{ type: 'post' }],
      validation: Rule => Rule.required()
    }
  ]
}
```

**schemas/author.ts:**
```typescript
export default {
  name: 'author',
  type: 'document',
  title: 'Author',
  fields: [
    {
      name: 'name',
      type: 'string',
      title: 'Name',
      validation: Rule => Rule.required()
    },
    {
      name: 'slug',
      type: 'slug',
      title: 'Slug',
      options: {
        source: 'name',
        maxLength: 96
      }
    },
    {
      name: 'image',
      type: 'image',
      title: 'Image',
      options: {
        hotspot: true
      }
    },
    {
      name: 'bio',
      type: 'text',
      title: 'Bio',
      rows: 4
    }
  ]
}
```

### 5. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see your blog.

### 6. Deploy

Deploy to Vercel for the best experience:

```bash
npm install -g vercel
vercel
```

## Project Structure

```
blog-website/
├── src/
│   ├── app/
│   │   ├── admin/          # Admin dashboard
│   │   ├── api/            # API routes
│   │   ├── categories/     # Categories page
│   │   ├── category/       # Individual category pages
│   │   ├── post/           # Individual post pages
│   │   ├── search/         # Search page
│   │   ├── tags/           # Tags page
│   │   ├── tag/            # Individual tag pages
│   │   ├── feed.xml/       # RSS feed
│   │   ├── sitemap.ts      # Sitemap generation
│   │   ├── globals.css     # Global styles
│   │   ├── layout.tsx      # Root layout
│   │   └── page.tsx        # Homepage
│   ├── components/
│   │   ├── CommentSection.tsx
│   │   ├── Header.tsx
│   │   ├── Pagination.tsx
│   │   ├── PortableText.tsx
│   │   └── PostCard.tsx
│   ├── lib/
│   │   └── sanityImage.ts
│   └── sanity/
│       ├── client.ts
│       ├── queries.ts
│       └── types.ts
├── public/
│   ├── robots.txt
│   └── ... (other static files)
├── .env.local.example
├── next.config.ts
├── package.json
├── tailwind.config.ts
└── README.md
```

## Customization

### Styling

The blog uses Tailwind CSS for styling. Customize the design by:

1. Modifying the Tailwind configuration in `tailwind.config.ts`
2. Updating component styles in the component files
3. Changing the color scheme in `globals.css`

### Content Management

- Use Sanity Studio to manage your content
- Access the admin dashboard at `/admin`
- Customize the schema to fit your content needs

### Features

- **Comments:** Integrated comment system with Sanity
- **Search:** Full-text search across posts
- **Categories & Tags:** Organize content with taxonomies
- **SEO:** Automatic meta tags, sitemap, and RSS feed
- **Dark Mode:** Toggle between light and dark themes

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

For questions or issues, please open an issue on GitHub or contact the maintainers.
