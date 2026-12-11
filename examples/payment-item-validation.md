# Payment item validation

Historical excerpt from `app/schema.py`, illustrating validation of a payment item. This is a source sample, not a complete operational payment schema.

```python
class Item(BaseModel):
    title: str
    unit_price: float
    quantity: int
    currency_id: str = "ARS"

    @validator("unit_price")
    def validate_unit_price(cls, value):
        if value <= 0:
            raise ValueError("unit_price must be greater than 0")
        return value

    @validator("quantity")
    def validate_quantity(cls, value):
        if value <= 0:
            raise ValueError("quantity must be greater than 0")
        return value
```
