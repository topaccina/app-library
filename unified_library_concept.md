
# Unified Library with Domain Views

## Concept

The platform uses a **single unified catalog** to manage all objects:

- datasets  
- workflows  
- analysis (dashboards, notebooks)  
- scripts  
- models  
- domain objects (e.g. Test Rules)

Each object is stored once and described using **metadata**:

- object type
- domain
- tags
- product scope
- version

Domain products (e.g. TestOps, MLOps) **do not create separate libraries**.  
They provide **filtered views** of the same catalog.

This ensures:
- no duplication
- consistent governance
- easy navigation
- reusable objects

---

## Important note

Different objects may use **different backend technologies**:

- datasets → lakehouse / warehouse
- workflows → orchestrator engine
- scripts → git storage
- dashboards → document storage
- models → model registry

However, thanks to the **unified catalog**, the user does not see this complexity.  
From the user perspective, everything appears as part of a **single coherent library**.

---

## Simplified Mental Model

ONE catalog  
ONE logical library  

MULTIPLE views depending on domain  

Core Library → generic objects  
TestOps → test rules + shared datasets  
MLOps → models + feature datasets  

Example:

DPAT rule = workflow + tag "testops"

---

## Simple Ontology Metadata Schema

Object  
id  
name  
type = dataset | workflow | analysis | script | model  
domain = core | testops | mlops  
product_scope = [core, testops, mlops]  
tags = [DPAT, GDBN, reliability, training, features]  
version  
dependencies  

---

## Visibility (Shadowing)

Base Library shows:

domain = core

TestOps shows:

product_scope contains testops

Example:

DPAT rule  
type = workflow  
domain = testops  
tags = [DPAT, reliability]  
visible only in TestOps  

Shared dataset:

wafer_features  
domain = core  
product_scope = [testops, mlops]  
visible in multiple products
