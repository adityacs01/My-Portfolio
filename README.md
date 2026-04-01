import React from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { motion } from "framer-motion";

export default function Portfolio() {
  return (
    <div className="min-h-screen bg-gray-100 p-6">
      {/* Header */}
      <header className="text-center mb-10">
        <h1 className="text-4xl font-bold">Aditya Kumar</h1>
        <p className="text-gray-600">Aspiring Software Developer</p>
      </header>

      {/* About Section */}
      <section className="mb-10">
        <Card className="rounded-2xl shadow-md">
          <CardContent className="p-6">
            <h2 className="text-2xl font-semibold mb-2">About Me</h2>
            <p>
              I am a beginner Software developer learning APIs, GitHub, and
              performance optimization. Currently working on improving my coding
              and development skills.
            </p>
          </CardContent>
        </Card>
      </section>

      {/* Skills */}
      <section className="mb-10">
        <h2 className="text-2xl font-semibold mb-4">Skills</h2>
        <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
          {["Java", "Python", "GitHub", "Postman"].map((skill, i) => (
            <motion.div
              key={i}
              whileHover={{ scale: 1.1 }}
              className="p-4 bg-white rounded-2xl shadow text-center"
            >
              {skill}
            </motion.div>
          ))}
        </div>
      </section>

      {/* Projects */}
      <section className="mb-10">
        <h2 className="text-2xl font-semibold mb-4">Projects</h2>
        <div className="grid md:grid-cols-2 gap-6">
          <Card className="rounded-2xl shadow">
            <CardContent className="p-4">
              <h3 className="text-xl font-bold">Project 1</h3>
              <p className="text-gray-600"> My Portfolio on GitHub .</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow">
            <CardContent className="p-4">
              <h3 className="text-xl font-bold">Project 2</h3>
              <p className="text-gray-600"> My Portfolio.</p>
            </CardContent>
          </Card>
        </div>
      </section>

      {/* Contact */}
      <section className="text-center">
        <h2 className="text-2xl font-semibold mb-4">Contact</h2>
        <a href="mailto:engadityacs@gmail.com">
          <Button className="rounded-2xl">engadityacs@gmail.com</Button>
        </a>
      </section>
    </div>
  );
}
