# Investigating Netflix Movies (1990s)

## Overview
Project ini bertujuan menganalisis data Netflix untuk memahami tren film di dekade 1990-an. Fokus utama: durasi film dan jumlah film Action pendek.

## Objectives
- Menemukan durasi film yang paling sering muncul pada tahun 1990-an
- Menghitung jumlah short Action movies (<90 menit)

## Dataset
File: `netflix_data.csv`  
Kolom penting: `title`, `release_year`, `duration`, `genre`

## Methodology
1. Filter data untuk movies yang dirilis antara 1990–1999  
2. Hitung durasi tersering (mode)  
3. Hitung jumlah film Action dengan durasi < 90 menit  

## Results
- Durasi tersering: 94 menit  
- Jumlah short Action movies: 7 film  

## Tools
- Python v3.8, Pandas  

## Author
adhamajid