# IAM Policy Levels in OCI

## Definition

IAM stands for Identity and Access Management.

An IAM Policy defines who can access OCI resources and what actions they can perform.

Policies are used to control access to OCI resources.

OCI policies can be written with different scopes, such as:

Tenancy level

Compartment level

Specific resource types within a compartment


## Basic IAM Flow

User
  ↓
Group
  ↓
IAM Policy
  ↓
Compartment
  ↓
OCI Resources/services

## Standard Policies :

<img width="677" height="211" alt="image" src="https://github.com/user-attachments/assets/13051c93-a60a-4d44-951b-40063f9edd66" />


The general structure is:

Allow 'subject' to 'verb' 'resource' in 'location'

Example:

Allow group Cloud-Engineers to manage all-resources in compartment Cloud-Engineering

