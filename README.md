# QurbaniHat

QurbaniHat is a livestock booking platform where users can explore Qurbani animals, compare details, and place bookings after authentication. The project focuses on a clean marketplace experience for cow and goat listings.

## Live Links

- Live site: https://qurbanihat-assignment-a8.vercel.app/
- GitHub repository: https://github.com/CreativeGhalib/QurbaniHat

## Screenshot

![QurbaniHat animal preview](./public/assets/deshi-shahi-cow.png)

## Tech Stack

- Next.js 16
- React 19
- JavaScript
- Tailwind CSS 4
- DaisyUI 5
- Better Auth
- MongoDB Atlas

## Main Features

- Home page with hero, featured animals, Qurbani tips, and top breeds
- All Animals page with price sorting
- Animal details page with booking form
- Email/password login and registration
- Google social login
- Protected profile and update profile pages
- Global loading state and custom not-found page
- Responsive layout for mobile, tablet, and desktop

## Dependencies

Main runtime dependencies from `package.json`:

- `next`
- `react`, `react-dom`
- `better-auth`
- `@better-auth/mongo-adapter`
- `mongodb`
- `react-hook-form`
- `react-hot-toast`
- `react-icons`
- `react-fast-marquee`
- `animate.css`
- `date-fns`

Development dependencies:

- `tailwindcss`
- `@tailwindcss/postcss`
- `daisyui`
- `eslint`
- `eslint-config-next`

## Run Locally

Clone the repository:

```bash
git clone https://github.com/CreativeGhalib/QurbaniHat.git
cd QurbaniHat
```

Install dependencies:

```bash
npm install
```

Create a `.env.local` file:

```env
MONGO_URI=mongodb://127.0.0.1:27017/qurbanihat
BETTER_AUTH_SECRET=replace-this-dev-secret
BETTER_AUTH_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

Start the development server:

```bash
npm run dev
```

Create a production build:

```bash
npm run build
npm start
```

## Deployment Notes

The app is deployed on Vercel. Add the same environment variables in the deployment dashboard and configure Google OAuth callback URL:

```text
https://qurbanihat-assignment-a8.vercel.app/api/auth/callback/google
```
