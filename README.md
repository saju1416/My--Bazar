# My--Bazar
<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BD Shopping | ডোমেইন ও হোস্টিং মার্কেটপ্লেস</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>body { font-family: 'Hind Siliguri', sans-serif; }</style>
    <script type="importmap">
    {
      "imports": {
        "@google/genai": "https://esm.sh/@google/genai@^1.38.0",
        "react-dom/": "https://esm.sh/react-dom@^19.2.3/",
        "react/": "https://esm.sh/react@^19.2.3/",
        "react": "https://esm.sh/react@^19.2.3"
      }
    }
    </script>
</head>
<body>
    <div id="root"></div>
    <script type="module" src="index.tsx"></script>
</body>
</html>
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

const rootElement = document.getElementById('root');
if (rootElement) {
  const root = ReactDOM.createRoot(rootElement);
  root.render(<React.StrictMode><App /></React.StrictMode>);
}
// আপনি চাইলে আপনার বর্তমান App.tsx কোডটি এখান থেকে কপি করতে পারেন।
// (এখানে আপনার পুরো App.tsx ফাইলের কোড থাকবে)
export interface Product {
  id: string;
  title: string;
  price: number;
  category: string;
  description: string;
  image_name: string;
  location: string;
  createdAt: number;
  seller: string;
  isPremium?: boolean;
}

export enum Category {
  MOBILE = 'মোবাইল',
  ELECTRONICS = 'ইলেক্ট্রনিক্স',
  LAPTOP = 'ল্যাপটপ',
  VEHICLE = 'গাড়ি',
  RENT = 'বাসা ভাড়া',
  HOSTING = 'হোস্টিং ও আইটি',
  FURNITURE = 'আসবাবপত্র',
  FASHION = 'ফ্যাশন',
  JOBS = 'চাকরি',
  OTHERS = 'অন্যান্য'
}
import { Category, Product } from './types';
export const INITIAL_PRODUCTS: Product[] = [
  {
    id: 'hosting-1',
    title: 'Cloud Hosting Elite Plan',
    category: Category.HOSTING,
    location: 'Dhaka',
    price: 1200,
    description: 'সেরা ক্লাউড হোস্টিং সার্ভিস। ৯৯.৯% আপটাইম গ্যারান্টি।',
    image_name: 'https://images.unsplash.com/photo-1558494949-ef010cbdcc51?auto=format&fit=crop&q=80&w=600',
    createdAt: Date.now(),
    seller: 'BD Shopping Admin',
    isPremium: true
  }
];
export const CATEGORY_ICONS: Record<string, string> = {
  [Category.MOBILE]: 'fa-mobile-screen-button',
  [Category.ELECTRONICS]: 'fa-plug',
  [Category.LAPTOP]: 'fa-laptop',
  [Category.VEHICLE]: 'fa-car',
  [Category.RENT]: 'fa-house',
  [Category.HOSTING]: 'fa-server',
  [Category.FURNITURE]: 'fa-couch',
  [Category.FASHION]: 'fa-shirt',
  [Category.JOBS]: 'fa-briefcase',
  [Category.OTHERS]: 'fa-globe'
};
import { GoogleGenAI, Type } from "@google/genai";
const getAIInstance = () => new GoogleGenAI({ apiKey: process.env.API_KEY });
export const analyzeProductImage = async (base64Image: string) => { /* logic */ };
export const smartSearch = async (query: string, availableProducts: string, location?: any) => { /* logic */ };
{
  "name": "AmarBazar",
  "requestFramePermissions": ["camera", "microphone", "geolocation"]
}
