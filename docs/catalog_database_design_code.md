## ERD Documentation
This document covers the database structure for the Beybalde X lab website.
This is written in DMBL (Database Markup Language).

## Database Schema

```dbml
Enum catalog.colors{
  blue
  red
  green
  yellow
  orange
  purple
  pink
  brown
  black
  white
  gray
  silver
  gold
  bronze
  clear  
}

Enum catalog.bey_type{
  attack
  defense
  stamina
  balance
}

Enum catalog.line{
  ux
  bx
  ux_infinity
  bx_infinity
}

Enum catalog.manufacturers{
  hasbro
  takara_tomy
}

Enum catalog.editions{
  standard_release
  alternate_colorway
  special_release
  collab_release
}

Enum catalog.bit_height{
  standard
  low
  high
  under
  variable
}


Table catalog.blades{
  id BIGINT [pk]
  name TEXT [unique, not null]
  bey_type catalog.bey_type [not null]
  only_simple_ratchets bool [not null]
  ratchet_integration bool [not null] 
  line catalog.line [not null]
  retool_of BIGINT [ref: >? catalog.blades.id]
}

Table catalog.ratchets{
  id BIGINT [pk]
  sides integer [not null, check: `sides BETWEEN 0 AND 9`] 
  height integer [not null, check: `(height BETWEEN 45 AND 85) AND height % 5 = 0`]
  is_simple bool [not null] 
  has_metal_ring bool [not null]

  indexes {
    (sides,height,is_simple,has_metal_ring) [unique]
  }
}

Table catalog.bits{
  id BIGINT [pk]
  name TEXT [unique, not null]
  bey_type catalog.bey_type [not null] 
  ratchet_integration bool [not null] 
  height catalog.bit_height [not null]
}

Table catalog.assist_blades{
  id BIGINT [pk]
  name TEXT [unique, not null]
  bey_type catalog.bey_type [not null] 
}

Table catalog.main_blades{
  id BIGINT [pk]
  name TEXT [unique, not null]
  bey_type catalog.bey_type [not null] 
}

Table catalog.metal_blades{
  id BIGINT [pk]
  name TEXT [unique, not null]
  bey_type catalog.bey_type [not null] 
}

Table catalog.over_blades{
  id BIGINT [pk]
  name TEXT [unique, not null]
  bey_type catalog.bey_type [not null] 
}

Table catalog.lock_chip{
  id BIGINT [pk]
  name TEXT [unique, not null]
}



Table catalog.bx_ux_combos{
  id BIGINT [pk]
  blade_id BIGINT [not null, ref: > catalog.blades.id] // Every bx or ux combo will need a blade and bit 
  ratchet_id BIGINT [ref: >? catalog.ratchets.id] 
  bit_id BIGINT [not null, ref: > catalog.bits.id] 

  indexes {
    (blade_id,ratchet_id,bit_id) [unique, note: 'NULLS NOT DISTINCT']
  }
}

Table catalog.cx_combos{
  id BIGINT [pk]
  lock_chip_id BIGINT [not null, ref: > catalog.lock_chip.id]
  main_blade_id BIGINT [ref: >? catalog.main_blades.id]
  over_blade_id BIGINT [ref: >? catalog.over_blades.id]
  metal_blade_id BIGINT [ref: >? catalog.metal_blades.id]
  assist_blade_id BIGINT [not null, ref: > catalog.assist_blades.id]
  ratchet_id BIGINT [ref: >? catalog.ratchets.id] 
  bit_id BIGINT [not null, ref: > catalog.bits.id] 
  checks {
    `main_blade_id IS NOT NULL AND (over_blade_id IS NULL AND metal_blade_id IS NULL) OR
    main_blade_id IS NULL AND (over_blade_id IS NOT NULL AND metal_blade_id IS NOT NULL)`
  }

  indexes {
    (lock_chip_id,main_blade_id,over_blade_id,metal_blade_id,assist_blade_id,ratchet_id,bit_id) [unique, note: 'NULLS NOT DISTINCT']
  }
}


Table catalog.variants{
  id BIGINT [pk]
  main_color catalog.colors [not null]
  secondary_color catalog.colors 
  metal_coat bool [not null]
  blade_id BIGINT [ref: >? catalog.blades.id]
  ratchet_id BIGINT [ref: >? catalog.ratchets.id]
  bit_id BIGINT [ref: >? catalog.bits.id]
  assist_blade_id BIGINT [ref: >? catalog.assist_blades.id]
  lock_chip_id BIGINT [ref: >? catalog.lock_chip.id]
  main_blade_id BIGINT [ref: >? catalog.main_blades.id]
  over_blade_id BIGINT [ref: >? catalog.over_blades.id]
  metal_blade_id BIGINT [ref: >? catalog.metal_blades.id]
  edition catalog.editions [not null]
  manufacturer catalog.manufacturers [not null] 
  

  indexes {
    (blade_id, edition,main_color,secondary_color,metal_coat, manufacturer) [unique, note: 'NULLS NOT DISTINCT; Partial unique index: WHERE blade_id IS NOT NULL']
    (ratchet_id, edition,main_color,secondary_color,metal_coat, manufacturer) [unique, note: 'NULLS NOT DISTINCT; Partial unique index: WHERE ratchet_id IS NOT NULL']
    (bit_id, edition,main_color,secondary_color,metal_coat, manufacturer) [unique, note: 'NULLS NOT DISTINCT; Partial unique index: WHERE bit_id IS NOT NULL']
    (assist_blade_id, edition,main_color,secondary_color,metal_coat, manufacturer) [unique, note: 'Partial unique index: WHERE assist_blade_id IS NOT NULL']
    (lock_chip_id, edition,main_color,secondary_color,metal_coat, manufacturer) [unique, note: 'NULLS NOT DISTINCT; Partial unique index: WHERE lock_chip_id IS NOT NULL']
    (main_blade_id, edition,main_color,secondary_color,metal_coat, manufacturer) [unique, note: 'NULLS NOT DISTINCT; Partial unique index: WHERE main_blade_id IS NOT NULL']
    (over_blade_id, edition,main_color,secondary_color,metal_coat, manufacturer) [unique, note: 'NULLS NOT DISTINCT; Partial unique index: WHERE over_blade_id IS NOT NULL']
    (metal_blade_id, edition,main_color,secondary_color,metal_coat, manufacturer) [unique, note: 'NULLS NOT DISTINCT; Partial unique index: WHERE metal_blade_id IS NOT NULL']
  }

  checks {
    `(CASE WHEN blade_id IS NOT NULL THEN 1 ELSE 0 END) +
    (CASE WHEN ratchet_id IS NOT NULL THEN 1 ELSE 0 END) +
    (CASE WHEN bit_id IS NOT NULL THEN 1 ELSE 0 END) +
    (CASE WHEN lock_chip_id IS NOT NULL THEN 1 ELSE 0 END) +
    (CASE WHEN main_blade_id IS NOT NULL THEN 1 ELSE 0 END) +
    (CASE WHEN assist_blade_id IS NOT NULL THEN 1 ELSE 0 END) +
    (CASE WHEN over_blade_id IS NOT NULL THEN 1 ELSE 0 END) +
    (CASE WHEN metal_blade_id IS NOT NULL THEN 1 ELSE 0 END) = 1`
  }
}
```

## Entity Relationship Diagram
![Database ERD](images/catalog_ERD.png)