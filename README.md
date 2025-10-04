# DesertIrrigationProblem
AI-powered system for optimizing saline water irrigation using LSTM models for prediction and a Deep Q-Network (DQN) agent for real-time decision-making.
# 🌱 Saline Irrigation Optimization

This repository contains a project developed as part of the FASI practical work (Option SIT), focusing on **intelligent irrigation management in saline water contexts**.  
The project combines **data preprocessing, time-series prediction with LSTM models, and reinforcement learning (DQN)** to optimize water usage and crop yield under salinity constraints.

---

## 📖 Project Overview

Facing the scarcity of freshwater resources and the challenges of soil salinization, traditional irrigation methods are no longer sufficient.  
This project proposes an **AI-based approach** to design a smart irrigation system that:
- Predicts crop water requirements using **LSTM neural networks**  
- Estimates agricultural yield with **growth-stage modeling**  
- Trains a **DQN reinforcement learning agent** to optimize irrigation strategies under saline water conditions  

The final system aims to maximize agricultural productivity while minimizing the negative impacts of salinity.

---

## ⚙️ Main Components

### 1. Data Preprocessing
- Handling missing values (months, categorical/numerical features)  
- Normalization and imputation strategies (median, most frequent)  
- Generation of synthetic data using **CTGAN**  
- Export of clean dataset: `data_plants_with_completed_columns.csv`  

### 2. Feature Engineering
- Sequential temporal features (irrigation volumes, days since irrigation)  
- Agro-hydrological variables (ET0, soil water balance, water stress)  
- Soil chemistry correlations (salinity, SAR, pH)  
- Stress salinity classification levels  

### 3. LSTM Models
- **LSTM-SWTD**: Predicts soil water demand based on temporal and environmental data  
- **LSTM-Yield**: Estimates crop yield based on growth stage, soil conditions, and meteorological factors  

### 4. Reinforcement Learning Environment
- Custom simulation environment (season-based irrigation cycles)  
- Integration with LSTM models for soil water and yield predictions  
- Agent rewards balancing **crop yield** and **salinity penalties**  

### 5. DQN Agent
- Deep Q-Network with dense layers, ReLU activation, and dropout  
- Epsilon-greedy exploration strategy with replay buffer  
- Learns optimal irrigation policy over simulated seasons  

