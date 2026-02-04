# Exotic Pet Adoption Portal.

![Pet Adoption Website](https://img.shields.io/badge/Status-Activo-brightgreen?style=for-the-badge).
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white).
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white).
![Responsive](https://img.shields.io/badge/Responsive-Yes-blue?style=for-the-badge).

## Project Description.

**Story User 2** is a modern, responsive website designed to promote the adoption of exotic pets and animal conservation.
This portal combines education about endangered species with information about conservation projects and adoption centers.

### Main Objectives.
- Facilitate the responsible adoption of exotic pets.
- Educate about animal conservation and endangered species.
- Promote conservation projects in Colombia.
- Provide detailed information about different species.

## Key Features.

### Responsive Design.
- **CSS Grid and Flexbox**: Modern and flexible layout.
- **Adaptive breakpoints**: Optimized for mobile, tablet, and desktop.
- **Responsive images**: Adapt to different screen sizes.
- **Mobile navigation**: Adaptive menu for small devices.

### User Interface.
- **Modern design**: Cards with hover effects and smooth transitions.
- **Attractive gradients**: Professional visual effects.
- **Clear typography**: Arial and Helvetica fonts for maximum readability.
- **Thematic colors**: Professional blue and gray palette.

### Features.
- **External navigation**: Links to official websites.
- **Contact form**: Login system with email and password.
- **Interactive gallery**: View pets with detailed information.
- **Back button**: Smooth navigation between pages.

## Featured Species.

### Exotic Pets Available.

1. **Pink Axolotl**
   - Critically endangered aquatic salamander.
   - Endemic to Mexico.

2. **Dumbo Octopus**
   - Deep-sea cephalopod mollusk.
   - Opisthoteuthidae family.

3. **Aye-Aye**
   - Strepsirrhine primate endemic to Madagascar.
   - Considered the “night spirit.”

4. **Bengal Tiger**
   - Most common tiger subspecies.
   - National animal of India and Bangladesh.

5. **Chihuahua**
   - Smallest dog breed in the world.
   - Originated in Mexico.

6. **Devilfish**
   - Deep-sea fish found in extreme depths.
   - Melanocetidae family.

## Conservation Projects.

### 1. **La Reserva Biopark**
- Conservation and environmental education.
- Located in Cundinamarca.
- Focus on native species.

### 2. **RUNAP National Parks**
- Single registry of protected areas in Colombia.
- National biodiversity management.
- Conservation coordination.

### 3. **Adoption Center**
- Network of animal rescue centers.
- Interactive map of locations.
- Responsible adoption process.

## Technologies Used.

| Technology | Version | Purpose |
|------------|---------|-----------|
| HTML5 | Latest | Semantic structure |
| CSS3 | Latest | Styles and responsive design |
| CSS Grid | - | Pet gallery layout |
| CSS Flexbox | - | Header and navigation design |
| CSS Custom Properties | - | Color variables |
| Responsive Design | - | Device adaptation |

## Installation and Use.

### Prerequisites.
- Modern web browser (Chrome, Firefox, Safari, Edge).
- No web server required to run.

### Installation Steps.

1. **Clone or download the project**
```bash
# If you have git installed
git clone [URL_OF_THE_REPOSITORY]

# Or simply download the files
```

2. **Open the website**
```bash
# Option 1: Open directly
open index.html

# Option 2: Use local server
python -m http.server 8000
# Then visit http://localhost:8000
   ```

3. **Browsing the site**
   - Home page: Information and projects.
   - Pets page: Complete gallery of species.
   - External links: Official conservation sites.

## File Structure.

### Main Files.
- **`index.html`**: Home page with general information.
- **`pets.html`**: Gallery of exotic pets.
- **`styles.css`**: All website styles.

### Resources.
- **`img/`**: Folder with all images on the site.
  - Pet images in JPEG format.
  - Project and conservation images.
  - Avatar for login form.

## Style Guide.

### Main CSS Variables.
```css
:root {
    --primary: #2c3e50;        /* Primary color (navy blue) */
    --accent: #3498db;         /* Accent color (light blue) */
    --accent-hover: #2980b9;   /* Hover color */
    --border: #ddd;           /* Border color */
}
```

### Layouts Used.
- **Header**: Flexbox with space between title and navigation.
- **Projects**: CSS Grid with responsive columns.
- **Gallery**: Responsive grid with pet cards.
- **Form**: Centered design with glassmorphism effects.

## Customization.

### Change Colors.
Modify the CSS variables in `:root`:
```css
:root {
    --primary: #your-primary-color;
    --accent: #your-accent-color;
}
```

### Add New Pets.
1. Add image to the `img/` folder.
2. Edit `pets.html` with new `.pet-card` item.
3. Include detailed information about the species.

### Modify Projects.
1. Edit the `.projects-grid` section in `index.html`.
2. Update external links as appropriate.
3. Change project images.

## Links of Interest.

- **Developer's GitHub**: [juadmazo01707-wq](https://github.com/juadmazo01707-wq).
- **Bioparque La Reserva**: [Official Website](https://www.bioparquelareserva.com).
- **RUNAP**: [National Registry of Protected Areas](https://runap.parquesnacionales.gov.co).
- **Location**: [See on map](https://surl.li/bgnqzz).

## Development Notes.

### Features Implemented.
- Fully responsive design.
- Smooth navigation between pages.
- Hover effects and transitions.
- Functional contact form.
- Optimized image gallery.
- Links to real conservation projects.

### Possible Future Improvements.
- [ ] Integrate JavaScript for advanced functionality.
- [ ] Add pet search system.
- [ ] Implement real adoption form.
- [ ] Add more species to the gallery.
- [ ] Include testimonials from adopters.
- [ ] Integrate social media.

## Project Structure.

```
Story user 2/
├── index.html          # Main page.
├── pets.html           # Exotic pet gallery.
├── styles.css          # Main stylesheet.
├── img/                # Image directory.
│   ├── ajolote.jpeg    # Aquatic salamander.
│   ├── bengala.jpg     # Bengal tiger.
│   ├── biopark.jpg     # La Reserva Biopark.
│   ├── chihuahua.jpeg  # Chihuahua dog breed.
│   ├── lemur.jpeg      # Aye-Aye lemur.
│   ├── login.jpg       # Avatar image.
│   ├── map.png         # Map of adoption centers.
│   ├── devilfish.jpg   # Abyssal devilfish.
│   ├── octopus.jpeg    # Dumbo octopus.
│   └── runap.jpg       # RUNAP National Parks.
└── README.md           # This file.
```