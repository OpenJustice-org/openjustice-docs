# Offense Codes

OpenJustice includes a hierarchical offense categorization system based on Sierra Leone's penal code. This system is fully configurable for deployment in other African countries.

## Overview

- **Total Categories:** 20+ main categories
- **Subcategories:** Hierarchical (parent-child relationships)
- **Code Format:** Alphanumeric (e.g., `THEFT-01`, `ASSAULT-02`)
- **Customizable:** Per-country configuration via `OffenseCategory` model

---

## Sierra Leone Offense Categories

### 1. Theft (THEFT)

**Description:** Unlawful taking of another's property with intent to permanently deprive.

| Code | Name | Description |
|------|------|-------------|
| THEFT-01 | Petty Theft | Theft of property valued under Le 500,000 |
| THEFT-02 | Grand Theft | Theft of property valued over Le 500,000 |
| THEFT-03 | Theft from Vehicle | Breaking into vehicles to steal contents |
| THEFT-04 | Shoplifting | Theft from retail establishments |
| THEFT-05 | Employee Theft | Theft by employees from employers |

### 2. Assault (ASSAULT)

**Description:** Intentional act causing physical harm or apprehension of harm.

| Code | Name | Description |
|------|------|-------------|
| ASSAULT-01 | Simple Assault | Minor physical harm without weapons |
| ASSAULT-02 | Aggravated Assault | Serious physical harm or use of deadly weapon |
| ASSAULT-03 | Domestic Violence | Assault against family or household member |
| ASSAULT-04 | Sexual Assault | Non-consensual sexual contact |
| ASSAULT-05 | Assault on Officer | Assault against law enforcement officer |

### 3. Robbery (ROBBERY)

**Description:** Taking property from a person by force or threat of force.

| Code | Name | Description |
|------|------|-------------|
| ROBBERY-01 | Armed Robbery | Robbery using firearm or deadly weapon |
| ROBBERY-02 | Unarmed Robbery | Robbery without weapons |
| ROBBERY-03 | Carjacking | Theft of motor vehicle by force |
| ROBBERY-04 | Highway Robbery | Robbery on public roads |
| ROBBERY-05 | Bank Robbery | Robbery of financial institution |

### 4. Burglary (BURGLARY)

**Description:** Unlawful entry into a structure with intent to commit crime.

| Code | Name | Description |
|------|------|-------------|
| BURGLARY-01 | Residential Burglary | Breaking into homes or apartments |
| BURGLARY-02 | Commercial Burglary | Breaking into businesses or offices |
| BURGLARY-03 | Aggravated Burglary | Burglary with weapons or violence |

### 5. Fraud (FRAUD)

**Description:** Intentional deception for personal gain or to damage another.

| Code | Name | Description |
|------|------|-------------|
| FRAUD-01 | Identity Theft | Using another's identity for financial gain |
| FRAUD-02 | Credit Card Fraud | Unauthorized use of credit/debit cards |
| FRAUD-03 | Wire Fraud | Fraud using electronic communications |
| FRAUD-04 | Insurance Fraud | False insurance claims |
| FRAUD-05 | Real Estate Fraud | Deception in property transactions |
| FRAUD-06 | Impersonation | Falsely representing oneself as another |

### 6. Murder (MURDER)

**Description:** Unlawful killing of another human being with malice aforethought.

| Code | Name | Description |
|------|------|-------------|
| MURDER-01 | First Degree Murder | Premeditated, intentional killing |
| MURDER-02 | Second Degree Murder | Intentional killing without premeditation |
| MURDER-03 | Manslaughter | Unlawful killing without malice |
| MURDER-04 | Vehicular Homicide | Killing by reckless driving |

### 7. Kidnapping (KIDNAPPING)

**Description:** Unlawful taking and confinement of a person against their will.

| Code | Name | Description |
|------|------|-------------|
| KIDNAPPING-01 | Adult Kidnapping | Abduction of adult person |
| KIDNAPPING-02 | Child Abduction | Kidnapping of minor child |
| KIDNAPPING-03 | Ransom Kidnapping | Kidnapping for ransom demand |

### 8. Sexual Offenses (SEXUAL)

**Description:** Crimes of a sexual nature.

| Code | Name | Description |
|------|------|-------------|
| SEXUAL-01 | Rape | Non-consensual sexual intercourse |
| SEXUAL-02 | Child Sexual Abuse | Sexual abuse of minors |
| SEXUAL-03 | Indecent Exposure | Public exposure of private parts |
| SEXUAL-04 | Prostitution | Offering/soliciting sexual services for pay |
| SEXUAL-05 | Human Trafficking | Trafficking for sexual exploitation |

### 9. Drug Offenses (DRUGS)

**Description:** Crimes related to controlled substances.

| Code | Name | Description |
|------|------|-------------|
| DRUGS-01 | Drug Possession | Possession of illegal drugs |
| DRUGS-02 | Drug Distribution | Selling or distributing drugs |
| DRUGS-03 | Drug Manufacturing | Production of illegal drugs |
| DRUGS-04 | Drug Trafficking | Large-scale drug transportation |

### 10. Weapons Offenses (WEAPONS)

**Description:** Illegal possession or use of weapons.

| Code | Name | Description |
|------|------|-------------|
| WEAPONS-01 | Illegal Firearm Possession | Possession without license |
| WEAPONS-02 | Concealed Weapon | Carrying concealed weapon illegally |
| WEAPONS-03 | Weapons Trafficking | Illegal sale/distribution of weapons |

### 11. Vandalism (VANDALISM)

**Description:** Intentional destruction or defacement of property.

| Code | Name | Description |
|------|------|-------------|
| VANDALISM-01 | Property Damage | Destruction of private property |
| VANDALISM-02 | Graffiti | Defacing with paint or markings |
| VANDALISM-03 | Arson | Intentional fire setting |

### 12. Cybercrime (CYBER)

**Description:** Crimes committed using computers or the internet.

| Code | Name | Description |
|------|------|-------------|
| CYBER-01 | Hacking | Unauthorized computer access |
| CYBER-02 | Online Fraud | Internet-based scams and fraud |
| CYBER-03 | Cyberbullying | Online harassment and intimidation |
| CYBER-04 | Child Exploitation Online | Online sexual exploitation of minors |

### 13. Corruption (CORRUPTION)

**Description:** Abuse of public office for private gain.

| Code | Name | Description |
|------|------|-------------|
| CORRUPTION-01 | Bribery | Offering/accepting bribes |
| CORRUPTION-02 | Embezzlement | Theft of entrusted funds |
| CORRUPTION-03 | Money Laundering | Concealing illegal money sources |
| CORRUPTION-04 | Official Misconduct | Abuse of official position |

### 14. Traffic Offenses (TRAFFIC)

**Description:** Violations of traffic and road safety laws.

| Code | Name | Description |
|------|------|-------------|
| TRAFFIC-01 | DUI/DWI | Driving under influence |
| TRAFFIC-02 | Reckless Driving | Dangerous driving behavior |
| TRAFFIC-03 | Hit and Run | Leaving accident scene |
| TRAFFIC-04 | Driving Without License | Operating vehicle unlicensed |

### 15. Public Order Offenses (PUBLIC)

**Description:** Crimes disrupting public peace and order.

| Code | Name | Description |
|------|------|-------------|
| PUBLIC-01 | Disorderly Conduct | Behavior disrupting public order |
| PUBLIC-02 | Public Intoxication | Being drunk in public place |
| PUBLIC-03 | Rioting | Violent public disturbance |
| PUBLIC-04 | Unlawful Assembly | Gathering with intent to cause disturbance |

### 16. Wildlife Offenses (WILDLIFE)

**Description:** Crimes against protected wildlife and natural resources.

| Code | Name | Description |
|------|------|-------------|
| WILDLIFE-01 | Poaching | Illegal hunting of wildlife |
| WILDLIFE-02 | Wildlife Trafficking | Illegal trade in animals/parts |
| WILDLIFE-03 | Illegal Logging | Unauthorized forest exploitation |

### 17. Immigration Offenses (IMMIGRATION)

**Description:** Violations of immigration laws.

| Code | Name | Description |
|------|------|-------------|
| IMMIGRATION-01 | Illegal Entry | Entering country illegally |
| IMMIGRATION-02 | Overstaying Visa | Remaining beyond authorized period |
| IMMIGRATION-03 | Human Smuggling | Facilitating illegal border crossing |

### 18. Environmental Crimes (ENVIRONMENTAL)

**Description:** Crimes against the environment.

| Code | Name | Description |
|------|------|-------------|
| ENVIRONMENTAL-01 | Illegal Dumping | Disposing waste illegally |
| ENVIRONMENTAL-02 | Pollution | Contaminating air, water, or soil |
| ENVIRONMENTAL-03 | Illegal Mining | Unauthorized mining operations |

### 19. White Collar Crime (WHITECOLLAR)

**Description:** Financially motivated non-violent crimes by professionals.

| Code | Name | Description |
|------|------|-------------|
| WHITECOLLAR-01 | Tax Evasion | Illegal non-payment of taxes |
| WHITECOLLAR-02 | Securities Fraud | Stock market manipulation |
| WHITECOLLAR-03 | Insider Trading | Using confidential info for profit |

### 20. Other Offenses (OTHER)

**Description:** Miscellaneous crimes not fitting other categories.

| Code | Name | Description |
|------|------|-------------|
| OTHER-01 | Contempt of Court | Disobeying court orders |
| OTHER-02 | Perjury | Lying under oath |
| OTHER-03 | Obstruction of Justice | Interfering with legal process |

---

## Customization for Other Countries

### Example: Ghana

```typescript
const ghanaOffenses = [
  {
    code: 'CYBERCRIME-05',
    name: 'Social Media Fraud',
    description: 'Fraud committed via social media platforms (Sakawa)',
    parentId: 'CYBER',
  },
  {
    code: 'LAND-01',
    name: 'Land Fraud',
    description: 'Fraudulent sale of same land to multiple buyers',
    parentId: 'FRAUD',
  },
];
```

### Example: Nigeria

```typescript
const nigeriaOffenses = [
  {
    code: 'ADVANCE-FEE-01',
    name: '419 Fraud',
    description: 'Advance-fee fraud schemes',
    parentId: 'FRAUD',
  },
  {
    code: 'CULTISM-01',
    name: 'Cult Activity',
    description: 'Involvement in secret cult organizations',
    parentId: 'PUBLIC',
  },
];
```

---

## Database Configuration

### Adding Offense Categories

```typescript
// API: POST /api/v1/framework/offense-categories
{
  "code": "THEFT-06",
  "name": "Motorcycle Theft",
  "description": "Theft of motorcycles (common in urban areas)",
  "parentId": "uuid-of-theft-category",
  "isActive": true,
  "sortOrder": 6
}
```

### Hierarchical Structure

```typescript
{
  "code": "THEFT",
  "name": "Theft",
  "parentId": null,  // Top-level category
  "children": [
    {
      "code": "THEFT-01",
      "name": "Petty Theft",
      "parentId": "THEFT"
    },
    {
      "code": "THEFT-02",
      "name": "Grand Theft",
      "parentId": "THEFT"
    }
  ]
}
```

---

## Best Practices

### 1. Align with National Penal Code

Ensure offense categories match your country's legal framework.

### 2. Use Clear Codes

```typescript
// Good: Descriptive and unique
"THEFT-01" - Petty Theft

// Bad: Ambiguous
"T1" - ?
```

### 3. Maintain Hierarchy

Group related offenses under parent categories for easier filtering.

### 4. Regular Updates

Review and update categories as laws change.

### 5. Internationalization

Prepare for multi-language support by storing translations:

```typescript
{
  "code": "THEFT-01",
  "name": {
    "en": "Petty Theft",
    "fr": "Petit Vol",
    "ar": "سرقة صغيرة"
  }
}
```

---

**See Also:**
- [Framework Configuration](../04-api-reference/framework-config.md)
- [Country Customization](../05-guides/configuration/country-customization.md)
- [Case Management](../04-api-reference/cases.md)
