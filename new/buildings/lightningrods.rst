.. index:: Buildings; Rudimentary lightning rods

Lightning Rods
~~~~~~~~~~~~~~

Lightning rods attract Lightning Storms and optionally modify their damage.

:tagdef:`[BuildingType]LightningRod=boolean`
  Specifies whether this building attracts lightning. If this building occupies the
  randomly chosen cell, a cloud can form above it regardless of cloud separation. Defaults to :value:`no`.
:tagdef:`[BuildingType]LightningRod.Modifier=float - modifier`
  Buildings with :tag:`LightningRod=yes` set being hit by lightning get the
  damage multiplied by this value. Values less than 1.0 reduce damage, larger
  values increase the damage. Defaults to :value:`1.0`.

.. note:: This logic is likely to be expanded in future versions.

.. versionadded:: 0.2
