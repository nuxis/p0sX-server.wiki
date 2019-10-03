Set item to the item you want applied for the category (Brusrabatt).

Add the following code for running on the category number 3:
`
(cart) => {
    const sodas = cart.filter(line => line.item.category ===3)
    const count = Math.floor(sodas.length/2)
    return {
        used: sodas.slice(0, count + 1),
        count: count
    }
}
`