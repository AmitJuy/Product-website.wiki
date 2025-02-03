import React, { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";

const products = [
  { id: 1, name: "Laptop", price: 1000, image: "https://via.placeholder.com/150" },
  { id: 2, name: "Smartphone", price: 500, image: "https://via.placeholder.com/150" },
  { id: 3, name: "Headphones", price: 100, image: "https://via.placeholder.com/150" }
];

export default function EcommerceApp() {
  const [cart, setCart] = useState([]);

  const addToCart = (product) => {
    setCart([...cart, product]);
  };

  const removeFromCart = (index) => {
    setCart(cart.filter((_, i) => i !== index));
  };

  return (
    <div className="p-6">
      <h1 className="text-2xl font-bold mb-4">Product Store</h1>
      <div className="grid grid-cols-3 gap-4">
        {products.map((product) => (
          <Card key={product.id} className="p-4">
            <img src={product.image} alt={product.name} className="mb-2" />
            <CardContent>
              <h2 className="text-lg font-semibold">{product.name}</h2>
              <p className="text-gray-700">${product.price}</p>
              <Button onClick={() => addToCart(product)} className="mt-2">Add to Cart</Button>
            </CardContent>
          </Card>
        ))}
      </div>
      <h2 className="text-xl font-bold mt-6">Shopping Cart</h2>
      <ul className="mt-2">
        {cart.map((item, index) => (
          <li key={index} className="flex justify-between bg-gray-200 p-2 rounded-md mt-2">
            {item.name} - ${item.price}
            <Button onClick={() => removeFromCart(index)} className="ml-4">Remove</Button>
          </li>
        ))}
      </ul>
    </div>
  );
}
