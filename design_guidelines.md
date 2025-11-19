# Design Guidelines: Elegant Minimalist Website

## Design Approach
**Reference-Based + Custom Aesthetic**: High-end minimalist design inspired by luxury brands (Aesop, The Line, Net-a-Porter) with a distinctive two-column vertical split structure. Heavy emphasis on negative space, structure, and restrained elegance.

## Core Aesthetic Principles
- Elegant, high-end, and minimalist
- Heavy emphasis on structure and negative space
- Luxurious sophistication through restraint
- Professional, timeless visual language

## Color Palette
**The "Creamy Split"** - Two-tone warm neutrals defining the layout:
- **Primary Background** (Left columns): Very light warm cream/off-white (#f8f6f1)
- **Secondary Background** (Right columns): Slightly darker warm pale beige/peach (#f5eee1)
- **Dividers**: Very thin, light lines separating sections
- **Text**: High contrast black for readability
- **Accents**: Minimal use, black outlined buttons

## Typography System

**Headings (H1, H2)**:
- Font: High-contrast classic serif (Playfair Display, Cormorant Garamond, or similar Didot/Bodoni style)
- Style: Large, stacked, luxurious
- Weight: 400-700
- Treatment: Generous letter-spacing for elegance

**Body Text**:
- Font: Clean modern serif (Crimson Text) or refined sans-serif (Inter, Poppins)
- Highly legible for long-form reading
- Weights: 300 (light), 400 (regular), 600 (medium)

## Layout System

**Core Structure**: Consistent **Two-Column Vertical Split** (50/50) across all main content blocks
- Visual separation via vertical dividing line and background color contrast
- Desktop: Side-by-side columns
- Mobile: Stack columns vertically, maintaining visual hierarchy

**Spacing Primitives**: Tailwind units of 4, 6, 8, 12, 16, 20, 24 for consistent rhythm

## Component Specifications

### A. Header & Navigation
**Structure**: Minimalist top bar with thin horizontal separator
- **Branding**: Left-aligned site name/logo
- **Navigation Trigger**: Right-aligned, must read exactly "Menu [ + ]"
- **Menu Overlay**: Full-screen, clean navigation overlay with smooth transitions
- **Behavior**: Fixed/sticky header on scroll

### B. Hero/Introduction Section
**Layout**: Vertical Split Screen (Left/Right)
- **Left Column** (Primary bg #f8f6f1): Large, high-quality professional photograph filling the column
- **Right Column** (Secondary bg #f5eee1): 
  - Large stacked serif heading
  - Short descriptive paragraph
  - Outline CTA button (thin border, e.g., "Explore Services")
- **Divider**: Thin vertical line between columns

### C. Testimonial Section
**Layout**: Vertical Split Screen (Left/Right)
- **Left Column** (Primary bg): Large stacked serif heading (e.g., "What Our Clients Say")
- **Right Column** (Secondary bg):
  - Centered testimonial quote (elegant typography)
  - Attribution (client/couple name)
  - Small black circular dot indicators (carousel controls) beneath quote
- **Divider**: Thin vertical line between columns

### D. Footer
**Transition Strip**: Narrow full-width band of cropped image thumbnails above footer content

**Content Layout**: 3-4 columns on light background
- **Column 1**: Contact Information (Phone, Email)
- **Column 2**: Physical address with small black minimalist social media icons
- **Column 3**: Policy links (Privacy Policy, Terms & Conditions) - vertically stacked
- **Bottom Line**: Copyright and powered-by text, right-aligned, separated by thin horizontal line

## Interactive Elements

**Buttons**:
- Primary style: Thin outline (1-2px), transparent background
- Typography: Uppercase or small caps, generous letter-spacing
- Hover: Subtle fill or border color shift
- Padding: Generous internal spacing (px-8 py-4)

**Navigation Menu Overlay**:
- Full-screen takeover
- Smooth fade-in/slide transitions
- Large, spaced menu items
- Close trigger prominently placed

**Carousel Controls**:
- Small black circular dots
- Active state: Filled dot
- Inactive state: Outlined dot

## Images

**Hero Section**: 
- Large, high-quality professional photograph (lifestyle, product, or brand imagery)
- Full column coverage on left side
- Professional, aspirational quality
- Proper aspect ratio maintained responsively

**Footer Thumbnail Strip**:
- Narrow horizontal band of cropped images
- Creates visual transition to footer
- Multiple thumbnails creating a gallery preview effect

## Responsive Behavior

**Desktop (lg: 1024px+)**:
- Full 50/50 vertical split maintained
- Generous negative space
- Typography at full scale

**Tablet (md: 768px-1023px)**:
- Maintain vertical split with adjusted proportions (60/40 or stack for some sections)
- Reduce heading sizes proportionally
- Adjust spacing

**Mobile (< 768px)**:
- Stack all vertical splits into single column
- Maintain color blocking (alternate backgrounds)
- Image sections: Full-width, appropriate height
- Text sections: Generous padding, maintain hierarchy
- Menu trigger remains visible, overlay navigation essential

## Quality Standards
- Pixel-perfect alignment on vertical divider lines
- Consistent padding/margins across sections
- Professional image quality and optimization
- Smooth transitions on all interactive elements
- Impeccable typography hierarchy and spacing
- Generous negative space - resist urge to fill