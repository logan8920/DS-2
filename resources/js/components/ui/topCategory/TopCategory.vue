<template>
    <section class="py-10">
        <h2 class="text-2xl md:text-3xl font-semibold text-center capitalize mb-8">
            Top Categories of The Month
        </h2>

        <div class="overflow-x-auto px-4">
            <div class="flex gap-6 w-max">
                <!-- Category Item -->
                <div class="flex flex-col items-center text-center space-y-2 min-w-[190px]">
                    <a href="demo15-shop.html" class="w-[190px] h-[190px] rounded-full overflow-hidden bg-[#C1C6CC]">
                        <img src="assets/images/demos/demo15/categories/cat-1.jpg" alt="Category"
                            class="w-full h-full object-cover" />
                    </a>
                    <h4 class="text-sm font-medium">Fashion</h4>
                </div>

                <!-- Repeat for each category -->
                <div class="flex flex-col items-center text-center space-y-2 min-w-[190px]">
                    <a href="demo15-shop.html" class="w-[190px] h-[190px] rounded-full overflow-hidden bg-[#9BC4CA]">
                        <img src="assets/images/demos/demo15/categories/cat-2.jpg" alt="Category"
                            class="w-full h-full object-cover" />
                    </a>
                    <h4 class="text-sm font-medium">Shoes</h4>
                </div>

                <!-- Continue adding other items the same way -->
            </div>
        </div>
    </section>

</template>