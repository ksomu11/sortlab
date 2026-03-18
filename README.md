# SortLab — Sorting Algorithm Visualizer

> An interactive visualizer for 5 classic sorting algorithms with real-time animations, speed control, comparisons tracking, and Big O complexity reference.

## 🚀 Live Demo
Open `index.html` in any browser — no installation required.

## 🛠 Tech Stack
| Technology | Purpose |
|-----------|---------|
| HTML5 | Structure |
| CSS3 | Animations, custom properties, responsive layout |
| Vanilla JavaScript | Algorithm logic, async animations, DOM manipulation |

## ✨ Features
- **5 sorting algorithms** — Bubble, Selection, Insertion, Merge, Quick Sort
- **Real-time animation** — watch each comparison and swap happen live
- **Color coded bars** — purple (unsorted), yellow (comparing), red (swapping), green (sorted), pink (pivot)
- **Speed control** — from Slow to Blazing fast
- **Array size slider** — 10 to 100 elements
- **Live stats** — comparisons, swaps, array size, time elapsed
- **Big O complexity table** — best, average, worst case and space complexity for all 5 algorithms
- **New Array button** — generate a fresh random dataset anytime

## 📁 Project Structure
```
sortlab/
├── index.html    # Full application (self-contained)
└── README.md     # This file
```

## 🔍 Algorithms Implemented
| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |

## 📌 Problem Solved
Sorting algorithms are fundamental to computer science but hard to understand from code alone. SortLab makes them visual and intuitive — showing exactly which elements are being compared and swapped at every step, helping students learn faster and more effectively.

## 💡 What I Learned
- Implementing 5 classic sorting algorithms from scratch
- Using async/await with JavaScript for step-by-step animation
- Big O notation and algorithm complexity analysis
- DOM manipulation and dynamic rendering
- UX design for interactive educational tools

## 🔮 Future Improvements
- [ ] Add Heap Sort and Shell Sort
- [ ] Sound effects for comparisons and swaps
- [ ] Step-by-step mode (manual next button)
- [ ] Export sort history as GIF
- [ ] Side-by-side algorithm race mode

---
Built by Kawin Somu | CS Student
