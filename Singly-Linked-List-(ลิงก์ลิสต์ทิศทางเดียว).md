# อธิบายโค้ด Linked List: การแทรก Node

โค้ดนี้สร้าง **Singly Linked List** (ลิงก์ลิสต์ทิศทางเดียว) แล้วแทรกข้อมูลใหม่หลัง Node ที่กำหนด

## โค้ดทั้งหมด

```python
#สร้าง Node
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

#ฟังก์ชันแทรกข้อมูลระหว่าง Node
def insert_after(head, target_value, new_data):
    current = head
    while current is not None:
        if current.data == target_value:
            new_node = Node(new_data)
            new_node.next = current.next
            current.next = new_node
            print(f"แทรก {new_data} ต่อจาก {target_value} สำเร็จ!")
            return
        current = current.next

#ฟังก์ชัน Print Linked Lists
def print_list(head):
    current = head
    while current is not None:
        print(current.data, end=" -> ")
        current = current.next
    print("None")

# ==========================================
# ทดสอบการใช้งาน
# ==========================================
#การใส่ค่าลงใน Linked List
head = Node(10)
node2 = Node(20)
node3 = Node(30)

#การกำหนดให้แต่ละ Node เรียงต่อกัน
head.next = node2
node2.next = node3

#แสดง Linked Lists ก่อนแทรก
print_list(head)

#การเรียกฟังก์ชันเพื่อแทรกและแสดงข้อมูลหลังแทรก
insert_after(head, 20, 25)
print_list(head)
```

## ภาพรวมโครงสร้างข้อมูล

```
head → [10|•] → [20|•] → [30|None]
        data next
```

แต่ละ Node เก็บ 2 อย่าง คือ **ข้อมูล (data)** และ **ตัวชี้ไปยัง Node ถัดไป (next)**

---

## ส่วนที่ 1: คลาส Node

```python
class Node:
```
ประกาศคลาสชื่อ `Node` เป็น "แม่พิมพ์" สำหรับสร้าง Node แต่ละตัวในลิงก์ลิสต์

```python
    def __init__(self, data):
```
เมธอด `__init__` คือ **constructor** จะทำงานอัตโนมัติทุกครั้งที่สร้าง Node ใหม่ รับพารามิเตอร์ `data` คือค่าที่จะเก็บใน Node (ส่วน `self` คือตัว object เอง)

```python
        self.data = data
```
เก็บค่าที่รับเข้ามาไว้ในแอตทริบิวต์ `data` ของ Node นี้

```python
        self.next = None
```
กำหนดให้ตัวชี้ `next` เป็น `None` ไว้ก่อน หมายถึง "ตอนนี้ยังไม่มี Node ถัดไป"

---

## ส่วนที่ 2: ฟังก์ชัน insert_after

```python
def insert_after(head, target_value, new_data):
```
ฟังก์ชันแทรก Node ใหม่ รับ 3 ค่า:

- `head` : Node แรกของลิสต์ (จุดเริ่มต้น)
- `target_value` : ค่าของ Node ที่ต้องการแทรก "ต่อจาก"
- `new_data` : ข้อมูลของ Node ใหม่

```python
    current = head
```
สร้างตัวแปร `current` เป็น "ตัวเดินสำรวจ" เริ่มที่ Node แรก (ไม่ขยับ `head` โดยตรงเพื่อไม่ให้ตำแหน่งเริ่มต้นหาย)

```python
    while current is not None:
```
วนลูปเดินไปเรื่อย ๆ **ตราบใดที่ยังไม่ถึงท้ายลิสต์** (ท้ายลิสต์คือ `None`)

```python
        if current.data == target_value:
```
ตรวจว่า Node ที่ยืนอยู่ตอนนี้ มีค่าตรงกับที่ค้นหาหรือไม่

```python
            new_node = Node(new_data)
```
ถ้าเจอ ให้สร้าง Node ใหม่เก็บ `new_data`

```python
            new_node.next = current.next
```
**ขั้นตอนสำคัญ (1)** ให้ Node ใหม่ชี้ไปที่ Node ที่ `current` เคยชี้อยู่ (Node ถัดไปเดิม) ต้องทำก่อน ไม่งั้นจะสูญเสียการเชื่อมต่อกับ Node หลัง ๆ

```python
            current.next = new_node
```
**ขั้นตอนสำคัญ (2)** ให้ `current` ชี้มาที่ Node ใหม่ ตอนนี้ Node ใหม่ถูกสอดเข้าไปในสายโซ่แล้ว

```python
            print(f"แทรก {new_data} ต่อจาก {target_value} สำเร็จ!")
```
แสดงข้อความแจ้งผล โดยใช้ f-string แทนค่าตัวแปรลงในข้อความ

```python
            return
```
จบการทำงานของฟังก์ชันทันทีหลังแทรกเสร็จ (แทรกเพียงครั้งเดียวที่ค่าแรกที่เจอ)

```python
        current = current.next
```
ถ้ายังไม่ตรง ให้เลื่อน `current` ไปยัง Node ถัดไป แล้ววนตรวจใหม่

> **หมายเหตุ:** ถ้าหาค่า `target_value` ไม่เจอ ฟังก์ชันจะวนจนจบแล้วออกไปเฉย ๆ โดยไม่แจ้งอะไร (ไม่มี `else` หรือข้อความแจ้งว่าไม่พบ)

---

## ส่วนที่ 3: ฟังก์ชัน print_list

```python
def print_list(head):
```
ฟังก์ชันแสดงข้อมูลทั้งลิสต์ รับ `head` เป็นจุดเริ่มต้น

```python
    current = head
```
ตัวเดินสำรวจ เริ่มที่ Node แรก

```python
    while current is not None:
```
วนจนกว่าจะถึงท้ายลิสต์

```python
        print(current.data, end=" -> ")
```
พิมพ์ข้อมูลของ Node ปัจจุบัน แล้วตามด้วย ` -> ` โดย `end=" -> "` ทำให้ **ไม่ขึ้นบรรทัดใหม่** แต่ต่อท้ายด้วยลูกศรแทน

```python
        current = current.next
```
เลื่อนไป Node ถัดไป

```python
    print("None")
```
เมื่อออกจากลูปแล้ว พิมพ์ `None` เพื่อบอกว่าสุดทางของลิสต์ (และขึ้นบรรทัดใหม่)

---

## ส่วนที่ 4: ทดสอบการใช้งาน

```python
head = Node(10)
node2 = Node(20)
node3 = Node(30)
```
สร้าง Node 3 ตัว เก็บค่า 10, 20, 30 ตามลำดับ ตอนนี้ยังเป็น Node เดี่ยว ๆ ไม่ได้เชื่อมกัน `head` คือ Node แรก

```python
head.next = node2
node2.next = node3
```
เชื่อม Node เข้าด้วยกัน: `head → node2 → node3` ส่วน `node3.next` ยังเป็น `None` จึงเป็นท้ายลิสต์

```python
print_list(head)
```
แสดงลิสต์ก่อนแทรก

**ผลลัพธ์:**
```
10 -> 20 -> 30 -> None
```

```python
insert_after(head, 20, 25)
```
เรียกฟังก์ชันแทรก 25 ต่อจาก 20 ลำดับการทำงานภายใน:

| ขั้น | เหตุการณ์ |
|------|-----------|
| 1 | `current` = Node(10) → ไม่ใช่ 20 → เลื่อนต่อ |
| 2 | `current` = Node(20) → **ตรงกับ 20** |
| 3 | สร้าง Node(25) |
| 4 | `new_node.next` = Node(30) |
| 5 | `current.next` = Node(25) |

**ข้อความที่แสดง:**
```
แทรก 25 ต่อจาก 20 สำเร็จ!
```

```python
print_list(head)
```
แสดงลิสต์หลังแทรก

**ผลลัพธ์:**
```
10 -> 20 -> 25 -> 30 -> None
```

---

## ภาพเปรียบเทียบก่อน-หลังแทรก

```
ก่อน:   [10] → [20] ───────────→ [30] → None

หลัง:   [10] → [20] → [25] → [30] → None
                  ↑      ↑
         current.next   new_node.next
         (ชี้ใหม่)      (ชี้ไปที่ 30)
```

## สรุปประเด็นสำคัญ

- **ลำดับการเชื่อมต่อสำคัญมาก** ต้องทำ `new_node.next = current.next` **ก่อน** `current.next = new_node` ถ้าสลับกัน Node 30 จะหลุดจากลิสต์
- การแทรกใช้เวลา **O(1)** เมื่อรู้ตำแหน่งแล้ว แต่การค้นหา Node เป้าหมายใช้ **O(n)**
- ฟังก์ชันนี้แทรก "หลัง" Node ที่เจอเท่านั้น ไม่สามารถแทรกก่อน `head` ได้
# อธิบายโค้ด Linked List: การแทรก Node

โค้ดนี้สร้าง **Singly Linked List** (ลิงก์ลิสต์ทิศทางเดียว) แล้วแทรกข้อมูลใหม่หลัง Node ที่กำหนด

## โค้ดทั้งหมด

```python
#สร้าง Node
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

#ฟังก์ชันแทรกข้อมูลระหว่าง Node
def insert_after(head, target_value, new_data):
    current = head
    while current is not None:
        if current.data == target_value:
            new_node = Node(new_data)
            new_node.next = current.next
            current.next = new_node
            print(f"แทรก {new_data} ต่อจาก {target_value} สำเร็จ!")
            return
        current = current.next

#ฟังก์ชัน Print Linked Lists
def print_list(head):
    current = head
    while current is not None:
        print(current.data, end=" -> ")
        current = current.next
    print("None")

# ==========================================
# ทดสอบการใช้งาน
# ==========================================
#การใส่ค่าลงใน Linked List
head = Node(10)
node2 = Node(20)
node3 = Node(30)

#การกำหนดให้แต่ละ Node เรียงต่อกัน
head.next = node2
node2.next = node3

#แสดง Linked Lists ก่อนแทรก
print_list(head)

#การเรียกฟังก์ชันเพื่อแทรกและแสดงข้อมูลหลังแทรก
insert_after(head, 20, 25)
print_list(head)
```

## ภาพรวมโครงสร้างข้อมูล

```
head → [10|•] → [20|•] → [30|None]
        data next
```

แต่ละ Node เก็บ 2 อย่าง คือ **ข้อมูล (data)** และ **ตัวชี้ไปยัง Node ถัดไป (next)**

---

## ส่วนที่ 1: คลาส Node

```python
class Node:
```
ประกาศคลาสชื่อ `Node` เป็น "แม่พิมพ์" สำหรับสร้าง Node แต่ละตัวในลิงก์ลิสต์

```python
    def __init__(self, data):
```
เมธอด `__init__` คือ **constructor** จะทำงานอัตโนมัติทุกครั้งที่สร้าง Node ใหม่ รับพารามิเตอร์ `data` คือค่าที่จะเก็บใน Node (ส่วน `self` คือตัว object เอง)

```python
        self.data = data
```
เก็บค่าที่รับเข้ามาไว้ในแอตทริบิวต์ `data` ของ Node นี้

```python
        self.next = None
```
กำหนดให้ตัวชี้ `next` เป็น `None` ไว้ก่อน หมายถึง "ตอนนี้ยังไม่มี Node ถัดไป"

---

## ส่วนที่ 2: ฟังก์ชัน insert_after

```python
def insert_after(head, target_value, new_data):
```
ฟังก์ชันแทรก Node ใหม่ รับ 3 ค่า:

- `head` : Node แรกของลิสต์ (จุดเริ่มต้น)
- `target_value` : ค่าของ Node ที่ต้องการแทรก "ต่อจาก"
- `new_data` : ข้อมูลของ Node ใหม่

```python
    current = head
```
สร้างตัวแปร `current` เป็น "ตัวเดินสำรวจ" เริ่มที่ Node แรก (ไม่ขยับ `head` โดยตรงเพื่อไม่ให้ตำแหน่งเริ่มต้นหาย)

```python
    while current is not None:
```
วนลูปเดินไปเรื่อย ๆ **ตราบใดที่ยังไม่ถึงท้ายลิสต์** (ท้ายลิสต์คือ `None`)

```python
        if current.data == target_value:
```
ตรวจว่า Node ที่ยืนอยู่ตอนนี้ มีค่าตรงกับที่ค้นหาหรือไม่

```python
            new_node = Node(new_data)
```
ถ้าเจอ ให้สร้าง Node ใหม่เก็บ `new_data`

```python
            new_node.next = current.next
```
**ขั้นตอนสำคัญ (1)** ให้ Node ใหม่ชี้ไปที่ Node ที่ `current` เคยชี้อยู่ (Node ถัดไปเดิม) ต้องทำก่อน ไม่งั้นจะสูญเสียการเชื่อมต่อกับ Node หลัง ๆ

```python
            current.next = new_node
```
**ขั้นตอนสำคัญ (2)** ให้ `current` ชี้มาที่ Node ใหม่ ตอนนี้ Node ใหม่ถูกสอดเข้าไปในสายโซ่แล้ว

```python
            print(f"แทรก {new_data} ต่อจาก {target_value} สำเร็จ!")
```
แสดงข้อความแจ้งผล โดยใช้ f-string แทนค่าตัวแปรลงในข้อความ

```python
            return
```
จบการทำงานของฟังก์ชันทันทีหลังแทรกเสร็จ (แทรกเพียงครั้งเดียวที่ค่าแรกที่เจอ)

```python
        current = current.next
```
ถ้ายังไม่ตรง ให้เลื่อน `current` ไปยัง Node ถัดไป แล้ววนตรวจใหม่

> **หมายเหตุ:** ถ้าหาค่า `target_value` ไม่เจอ ฟังก์ชันจะวนจนจบแล้วออกไปเฉย ๆ โดยไม่แจ้งอะไร (ไม่มี `else` หรือข้อความแจ้งว่าไม่พบ)

---

## ส่วนที่ 3: ฟังก์ชัน print_list

```python
def print_list(head):
```
ฟังก์ชันแสดงข้อมูลทั้งลิสต์ รับ `head` เป็นจุดเริ่มต้น

```python
    current = head
```
ตัวเดินสำรวจ เริ่มที่ Node แรก

```python
    while current is not None:
```
วนจนกว่าจะถึงท้ายลิสต์

```python
        print(current.data, end=" -> ")
```
พิมพ์ข้อมูลของ Node ปัจจุบัน แล้วตามด้วย ` -> ` โดย `end=" -> "` ทำให้ **ไม่ขึ้นบรรทัดใหม่** แต่ต่อท้ายด้วยลูกศรแทน

```python
        current = current.next
```
เลื่อนไป Node ถัดไป

```python
    print("None")
```
เมื่อออกจากลูปแล้ว พิมพ์ `None` เพื่อบอกว่าสุดทางของลิสต์ (และขึ้นบรรทัดใหม่)

---

## ส่วนที่ 4: ทดสอบการใช้งาน

```python
head = Node(10)
node2 = Node(20)
node3 = Node(30)
```
สร้าง Node 3 ตัว เก็บค่า 10, 20, 30 ตามลำดับ ตอนนี้ยังเป็น Node เดี่ยว ๆ ไม่ได้เชื่อมกัน `head` คือ Node แรก

```python
head.next = node2
node2.next = node3
```
เชื่อม Node เข้าด้วยกัน: `head → node2 → node3` ส่วน `node3.next` ยังเป็น `None` จึงเป็นท้ายลิสต์

```python
print_list(head)
```
แสดงลิสต์ก่อนแทรก

**ผลลัพธ์:**
```
10 -> 20 -> 30 -> None
```

```python
insert_after(head, 20, 25)
```
เรียกฟังก์ชันแทรก 25 ต่อจาก 20 ลำดับการทำงานภายใน:

| ขั้น | เหตุการณ์ |
|------|-----------|
| 1 | `current` = Node(10) → ไม่ใช่ 20 → เลื่อนต่อ |
| 2 | `current` = Node(20) → **ตรงกับ 20** |
| 3 | สร้าง Node(25) |
| 4 | `new_node.next` = Node(30) |
| 5 | `current.next` = Node(25) |

**ข้อความที่แสดง:**
```
แทรก 25 ต่อจาก 20 สำเร็จ!
```

```python
print_list(head)
```
แสดงลิสต์หลังแทรก

**ผลลัพธ์:**
```
10 -> 20 -> 25 -> 30 -> None
```

---

## ภาพเปรียบเทียบก่อน-หลังแทรก

```
ก่อน:   [10] → [20] ───────────→ [30] → None

หลัง:   [10] → [20] → [25] → [30] → None
                  ↑      ↑
         current.next   new_node.next
         (ชี้ใหม่)      (ชี้ไปที่ 30)
```

## สรุปประเด็นสำคัญ

- **ลำดับการเชื่อมต่อสำคัญมาก** ต้องทำ `new_node.next = current.next` **ก่อน** `current.next = new_node` ถ้าสลับกัน Node 30 จะหลุดจากลิสต์
- การแทรกใช้เวลา **O(1)** เมื่อรู้ตำแหน่งแล้ว แต่การค้นหา Node เป้าหมายใช้ **O(n)**
- ฟังก์ชันนี้แทรก "หลัง" Node ที่เจอเท่านั้น ไม่สามารถแทรกก่อน `head` ได้
