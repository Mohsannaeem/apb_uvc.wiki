# Overview
# Features
* APB VIP with only two configurations 

* APB Master 

* APB Slave

* Passive Mode

* Active Mode

* APB Version 
# UML DIAGRAM
# Interface 
# APB3 Sequences Suit
***
` Sequence Name         | Description`
***
 `apb_base_seq           | APB Random read and write with random address`
***
 `apb_write_seq          | APB non-consecutive Write with random address of 32 bit range`
***
 `apb_read_seq           | APB non-consective read with random address of 32 bit range`
***
 `apb_b2b_write_seq      | APB consecutive write  transaction with random address where write will be done in 2 cycles only`
***
 `apb_b2b_read_seq       | APB consecutive read transaction with random address where write will be done in 2 cycles only`
***
# B2B Verification Environment  
![apv_uvc](https://github.com/Mohsannaeem/apb_uvc/assets/26227899/5b21ee98-16ee-459e-9c27-a9036e01e4b2)
# Files
# How to use