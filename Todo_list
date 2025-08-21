<?php
declare(strict_types=1);

// Initialize variables
$tasks = [];
$nextId = 1;


while (true) {
    echo "\n--- CLI TODO App Menu ---\n";
    echo "1. Add a new task\n";
    echo "2. Show all tasks\n";
    echo "3. Update a task\n";
    echo "4. Delete a task\n";
    echo "0. Exit\n";
    echo "-------------------------\n";
    echo "Enter your choice: ";

    $choice = trim(fgets(STDIN));

    switch ($choice) {
        case '1':
            addTask($tasks, $nextId);
            break;
        case '2':
            showTasks($tasks);
            break;
        case '3':
            updateTask($tasks);
            break;
        case '4':
            deleteTask($tasks);
            break;
        case '0':
            echo "Exiting application. Goodbye!\n";
            exit;
        default:
            echo "Invalid choice. Please try again.\n";
            break;
    }
}

function addTask(array &$tasks, int &$nextId): void
{
    echo "Enter task name: ";
    $name = trim(fgets(STDIN));

    if (strlen($name) === 0) {
        echo "Name cannot be empty!\n";
        return;
    }

    $tasks[$nextId] = ['name' => $name, 'status' => 'Pending'];
    $nextId++;
    echo "Task added.\n";
}


function showTasks(array $tasks): void
{
    if (empty($tasks)) {
        echo "No tasks to display.\n";
        return;
    }

    echo "--- Your Tasks ---\n";
    foreach ($tasks as $id => $task) {
        
       
        echo "ID: {$id} | Name: {$task['name']} | {$task['status']}\n";
    };
    echo "------------------\n";
}


function updateTask(array &$tasks): void
{
    echo "Enter task ID to update: ";
    $id = (int)trim(fgets(STDIN));

    if (!array_key_exists($id, $tasks)) {
        echo "Error: Task with ID {$id} not found!\n";
        return;
    }

    echo "Enter new name (or press Enter to skip): ";
    $newName = trim(fgets(STDIN));
    if (!empty($newName)) {
        $tasks[$id]['name'] = $newName;
    }

    echo "Enter new status (Done/Pending, or press Enter to skip): ";
    $newStatus = trim(fgets(STDIN));
    if (!empty($newStatus)) {

        $newStatus = strtolower($newStatus);
        if ($newStatus === 'done' || $newStatus === 'pending') {
            $tasks[$id]['status'] = ucfirst($newStatus);
        } else {
            echo "Invalid status provided. Status not updated.\n";
        }
    }

    echo "Task {$id} updated successfully.\n";
}


function deleteTask(array &$tasks): void
{
    echo "Enter task ID to delete: ";
    $id = (int)trim(fgets(STDIN));

    if (!array_key_exists($id, $tasks)) {
        echo "Error: Task with ID {$id} not found!\n";
        return;
    }


    unset($tasks[$id]);
    echo "Task {$id} deleted successfully.\n";

    
} ?>