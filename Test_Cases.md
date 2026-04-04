# Test Cases - Face Recognition System

---

## TC01: Launch Application
**Feature:** Homepage  
**Description:** Verify that the application launches successfully  

**Steps:**
1. Open the application  

**Expected Result:**  
Homepage should be displayed  

**Actual Result:**  
Homepage displayed successfully  

**Status:** Pass  

---

## TC02: Add New User
**Feature:** User Registration  
**Description:** Verify user can be added  

**Steps:**
1. Enter user name  
2. Click "Add"  

**Expected Result:**  
User should be added successfully  

**Actual Result:**  
User added successfully  

**Status:** Pass  

---

## TC03: Capture Images
**Feature:** Image Capture  

**Steps:**
1. Add a new user  

**Expected Result:**  
System captures ~300 images  

**Actual Result:**  
Images captured successfully  

**Status:** Pass  

---

## TC04: Train Model
**Feature:** Training  

**Steps:**
1. Complete image capture  

**Expected Result:**  
Training success message displayed  

**Actual Result:**  
Training completed successfully  

**Status:** Pass  

---

## TC05: Start Recognition
**Feature:** Recognition  

**Steps:**
1. Click recognition button  

**Expected Result:**  
Camera should open  

**Actual Result:**  
Camera opened successfully  

**Status:** Pass  

---

## TC06: Select User
**Feature:** User Selection  

**Steps:**
1. Select registered user  

**Expected Result:**  
User should be selected  

**Actual Result:**  
User selected successfully  

**Status:** Pass  

---

## TC07: Recognize Valid Face
**Feature:** Face Recognition  

**Steps:**
1. Show registered face  

**Expected Result:**  
Correct name displayed  

**Actual Result:**  
Name displayed correctly  

**Status:** Pass  

---

## TC08: Detect Unknown Face
**Feature:** Face Detection  

**Steps:**
1. Show unknown face  

**Expected Result:**  
Red rectangle shown  

**Actual Result:**  
Red rectangle displayed  

**Status:** Pass  
