# \# Error Analysis: False Positives \& False Negatives

# 

# To understand where our XGBoost churn prediction model struggles, we analyzed the top 10 False Positives (FP) and top 10 False Negatives (FN) from the validation set using our optimal probability threshold of 0.369.

# 

# \## 1. False Positives (Predicted Churn, Actually Retained)

# These are customers the model flagged as high-risk, but they ended up staying. Sending them retention discounts would result in \*\*wasted margin\*\* (unnecessary discounts given to loyal/retained customers).

# 

# | Customer ID | Predicted Probability | Actual Label |

# |-------------|-----------------------|--------------|

# | CUST00990   | 0.968                 | Retained (0) |

# | CUST02313   | 0.967                 | Retained (0) |

# | CUST00961   | 0.967                 | Retained (0) |

# | CUST02364   | 0.966                 | Retained (0) |

# | CUST01744   | 0.959                 | Retained (0) |

# | CUST00165   | 0.888                 | Retained (0) |

# | CUST00332   | 0.870                 | Retained (0) |

# | CUST01864   | 0.842                 | Retained (0) |

# | CUST01461   | 0.839                 | Retained (0) |

# | CUST00519   | 0.831                 | Retained (0) |

# 

# \*\*Why did the model miss?\*\* 

# These customers likely exhibited "churn-like" behavior right before the snapshot date (e.g., high recency, low recent web sessions, or a recent support ticket), but they had a sudden change of heart, perhaps triggered by an external marketing campaign, a new product launch they loved, or a spontaneous purchase. The model over-indexed on their recent drop in engagement.

# 

# \## 2. False Negatives (Predicted Retained, Actually Churned)

# These are the most dangerous errors. The model thought they were safe, but they left. We \*\*missed the opportunity\*\* to intervene and save them.

# 

# | Customer ID | Predicted Probability | Actual Label |

# |-------------|-----------------------|--------------|

# | CUST01731   | 0.357                 | Churned (1)  |

# | CUST02265   | 0.317                 | Churned (1)  |

# | CUST00377   | 0.280                 | Churned (1)  |

# | CUST00514   | 0.257                 | Churned (1)  |

# | CUST00369   | 0.251                 | Churned (1)  |

# | CUST01694   | 0.248                 | Churned (1)  |

# | CUST01425   | 0.238                 | Churned (1)  |

# | CUST00650   | 0.224                 | Churned (1)  |

# | CUST00427   | 0.162                 | Churned (1)  |

# | CUST01713   | 0.161                 | Churned (1)  |

# 

# \*\*Why did the model miss?\*\*

# These customers likely had strong historical metrics (high Frequency, high Monetary value, or high web engagement) which masked their sudden intent to leave. They might have been "silent churners"—customers who didn't complain to support (no negative sentiment tickets) but quietly switched to a competitor due to an unrecorded factor (e.g., a competitor's aggressive ad campaign). 

# 

# \## 3. Business Takeaway

# Because False Negatives result in the permanent loss of a customer's Lifetime Value (LTV), our decision to lower the threshold to \*\*0.369\*\* was correct. It is much cheaper to accidentally give a 10% discount to a False Positive (CUST00990) than to completely lose a high-value False Negative (CUST01731).

